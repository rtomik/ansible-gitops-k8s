# Restoring PostgreSQL from backup

Backups live in B2 and cover two CloudNativePG clusters in namespace `dbs`:

| Cluster | Databases |
|---|---|
| `postgres-cluster` | authentik, gitea, joplin-server, n8n, paperless, donetick, norish2, ... |
| `immich-database` | `app` (Immich) |

A base backup runs daily at 02:00 UTC and WAL is uploaded about every 5 minutes. You can
restore to any moment in the last 14 days, losing at most about 5 minutes of data.

**First make sure `kubectl` points at the home cluster.** In every new terminal:

```bash
kubectl config use-context home_k3s-kubeconfig
kubectl get nodes
```

You must see `master-01`, `master-02` and `master-03`. If not, stop. Switching context in another
terminal changes it here too.

**Which part do I need?**

| Situation | Go to |
|---|---|
| Deleted or corrupted data in one app, bad app upgrade | [A. Restore one database](#a-restore-one-database) |
| `postgres-cluster` is gone for good | [B. Rebuild postgres-cluster](#b-rebuild-postgres-cluster) |
| `immich-database` is gone for good | [C. Rebuild immich-database](#c-rebuild-immich-database) |
| One pod is broken, the others are fine | Not a restore. CNPG rebuilds replicas by itself |

Every restore goes into a **separate temporary cluster** first. Nothing touches live data
until the swap in step A4, and the old database is kept so you can go back.

Use `backups.postgresql.cnpg.io` in commands. Plain `kubectl get backup` shows Longhorn backups.

---

## A. Restore one database

Run all steps in the same terminal, because they share variables.

### A1. Choose what to restore

```bash
LIVE=postgres-cluster
DB=joplin-server
TARGET_TIME=""

NS=dbs
BUCKET=buckettest357578
ENDPOINT=https://s3.eu-central-003.backblazeb2.com
```

- For Immich use `LIVE=immich-database` and `DB=app`.
- Empty `TARGET_TIME` means the latest data. To go back, give a moment **before** the damage,
  with time zone: `TARGET_TIME="2026-12-08 14:30:00+01"`

Work out the backup folder and check there is a completed backup older than your target time:

```bash
SOURCE=$(kubectl get clusters.postgresql.cnpg.io $LIVE -n $NS -o jsonpath='{.spec.backup.barmanObjectStore.serverName}')
SOURCE=${SOURCE:-$LIVE}; echo "Backup folder: $SOURCE"
kubectl get backups.postgresql.cnpg.io -n $NS --sort-by=.metadata.creationTimestamp | grep "$LIVE.*completed" | tail -15
```

Ignore backups from before December 2026: those went to the old Garage storage, not to B2.

If you are coming from part B, set `SOURCE` to the **old** folder instead.

### A2. Start the temporary cluster

```bash
if [ "$LIVE" = immich-database ]; then
  IMAGE=ghcr.io/tensorchord/cloudnative-vectorchord:16.9-0.4.3
  PGCONF='shared_preload_libraries: ["vchord.so"]'
else
  IMAGE=ghcr.io/cloudnative-pg/postgresql:17.5
  PGCONF='parameters: {max_connections: "200"}'
fi
RECOVERY="source: src"
if [ -n "$TARGET_TIME" ]; then RECOVERY="$RECOVERY, recoveryTarget: {targetTime: \"$TARGET_TIME\"}"; fi

kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata: {name: pg-restore, namespace: $NS}
spec:
  instances: 1
  imageName: $IMAGE
  enableSuperuserAccess: true
  storage: {size: 20Gi, storageClass: longhorn}
  postgresql: {$PGCONF}
  bootstrap: {recovery: {$RECOVERY}}
  externalClusters:
    - name: src
      barmanObjectStore:
        serverName: $SOURCE
        destinationPath: s3://$BUCKET/postgresql
        endpointURL: $ENDPOINT
        s3Credentials:
          accessKeyId: {name: cnpg-backup-credentials, key: ACCESS_KEY_ID}
          secretAccessKey: {name: cnpg-backup-credentials, key: ACCESS_SECRET_KEY}
          region: {name: cnpg-backup-credentials, key: AWS_REGION}
        wal: {compression: gzip}
        data: {compression: gzip}
EOF
kubectl wait --for=condition=Ready clusters.postgresql.cnpg.io/pg-restore -n $NS --timeout=20m
```

The image's major version must match the backup. After upgrading PostgreSQL, update `IMAGE`.

**Look at the data before going on.** Is what you lost actually there?

```bash
kubectl exec -it -n $NS pg-restore-1 -c postgres -- psql -d "$DB"
```

If not, run step A6, pick another `TARGET_TIME`, and repeat from A2.

### A3. Copy it next to the live database

The app keeps running. This creates `<db>_restored` and leaves `<db>` alone. The copy runs inside
the database pod, so a dropped connection does not stop it.

```bash
PRIMARY=$(kubectl get clusters.postgresql.cnpg.io $LIVE -n $NS -o jsonpath='{.status.currentPrimary}')
PW=$(kubectl get secret pg-restore-superuser -n $NS -o jsonpath='{.data.password}' | base64 -d)

kubectl exec -i -n $NS $PRIMARY -c postgres -- env PGPASSWORD="$PW" DB="$DB" bash -c \
  'rm -f /run/pg-restore.log; cat > /run/pg-restore.sh; setsid nohup bash /run/pg-restore.sh > /run/pg-restore.log 2>&1 < /dev/null &' <<'EOF'
set -euo pipefail
SRC="host=pg-restore-rw user=postgres"
OWNER=$(psql "$SRC dbname=postgres" -Atc "select pg_get_userbyid(datdba) from pg_database where datname='$DB'")
[ -n "$OWNER" ] || { echo "Database $DB is not in the backup"; exit 1; }
dropdb --if-exists --force "${DB}_restored"
createdb -T template0 -E UTF8 --locale=C -O "$OWNER" "${DB}_restored"
pg_dump -Fc "$SRC dbname=$DB" | pg_restore --exit-on-error -d "${DB}_restored"
psql -v ON_ERROR_STOP=1 -qc "COMMENT ON DATABASE \"${DB}_restored\" IS 'COPY OK'"
echo "COPY OK: ${DB}_restored (owner $OWNER)"
EOF
```

Repeat this until it shows `COPY OK` (seconds for small databases, a few minutes for Joplin):

```bash
kubectl exec -n $NS $PRIMARY -c postgres -- tail -3 /run/pg-restore.log
```

If it shows an error instead, fix the cause and run the copy again. It starts over safely.

### A4. Swap

The app loses its connection for a moment. Anything written since the restore point is
left behind in `<db>_old`. The swap refuses to run if the copy did not finish.

```bash
kubectl exec -i -n $NS $PRIMARY -c postgres -- psql -v ON_ERROR_STOP=1 -v db="$DB" -v old="${DB}_old" -v new="${DB}_restored" <<'EOF'
SELECT EXISTS (SELECT FROM pg_database WHERE datname = :'new' AND shobj_description(oid, 'pg_database') = 'COPY OK')
   AND NOT EXISTS (SELECT FROM pg_database WHERE datname = :'old') AS ready \gset
\if :ready
ALTER DATABASE :"db" ALLOW_CONNECTIONS false;
SELECT count(pg_terminate_backend(pid)) AS disconnected FROM pg_stat_activity WHERE datname IN (:'db', :'new');
SELECT pg_sleep(1);
BEGIN;
ALTER DATABASE :"db" RENAME TO :"old";
ALTER DATABASE :"new" RENAME TO :"db";
ALTER DATABASE :"db" ALLOW_CONNECTIONS true;
COMMIT;
\echo SWAPPED
\else
\echo NOT SWAPPED: the copy is missing or unfinished, or an _old database already exists
\endif
EOF
```

- `NOT SWAPPED`: nothing was changed. Finish A3, or delete an `_old` left from an earlier restore (A6).
- Anything else than `SWAPPED` or `NOT SWAPPED`: check the state with the command below. If `<db>` shows
  `f` (connections refused), run A4 again, or reopen it with `ALTER DATABASE "<db>" ALLOW_CONNECTIONS true;`

```bash
kubectl exec -n $NS $PRIMARY -c postgres -- psql -Atc "select datname, datallowconn from pg_database where datname like '$DB%'"
```

Restart the app so it drops cached state, then check it in the browser:

```bash
kubectl get deploy,sts -A | grep -i <app>
kubectl rollout restart -n <namespace> deploy/<app>
```

### A5. Undo, if the restored data is wrong

```bash
kubectl exec -i -n $NS $PRIMARY -c postgres -- psql -v ON_ERROR_STOP=1 -v db="$DB" -v old="${DB}_old" -v new="${DB}_restored" <<'EOF'
SELECT EXISTS (SELECT FROM pg_database WHERE datname = :'old') AS ready \gset
\if :ready
ALTER DATABASE :"db" ALLOW_CONNECTIONS false;
SELECT count(pg_terminate_backend(pid)) AS disconnected FROM pg_stat_activity WHERE datname = :'db';
SELECT pg_sleep(1);
BEGIN;
ALTER DATABASE :"db" RENAME TO :"new";
ALTER DATABASE :"old" RENAME TO :"db";
ALTER DATABASE :"db" ALLOW_CONNECTIONS true;
COMMIT;
\echo UNDONE
\else
\echo NOTHING TO UNDO: there is no _old database
\endif
EOF
```

Restart the app again. The rejected copy stays as `<db>_restored`; running A3 again replaces it.

### A6. Clean up

Temporary cluster, safe to delete any time after `COPY OK`:

```bash
kubectl delete clusters.postgresql.cnpg.io pg-restore -n $NS
```

Old data. **This is permanent**, so wait a few days until you are sure:

```bash
kubectl exec -n $NS $PRIMARY -c postgres -- dropdb "${DB}_old"
```

---

## B. Rebuild postgres-cluster

Only when the cluster and its volumes are truly lost. Kubernetes, Longhorn and your
`group_vars/all/vault.yml` plus `.vault` must be in place. **Without those two files you
cannot reach the backups, so keep a copy outside the cluster.**

**B1.** Create a new, empty cluster with all users and passwords:

```bash
ansible-playbook playbooks/main.yaml --tags infra:postgres
```

**B2.** Give it a **new backup folder** before turning backups on. It must never write into
the old folder, which you are about to restore from:

```bash
NEW=postgres-cluster-$(date +%Y%m%d); echo $NEW
kubectl patch clusters.postgresql.cnpg.io postgres-cluster -n dbs --type merge -p '{"spec":{"backup":{"barmanObjectStore":{
  "serverName":"'$NEW'",
  "destinationPath":"s3://buckettest357578/postgresql",
  "endpointURL":"https://s3.eu-central-003.backblazeb2.com",
  "s3Credentials":{"accessKeyId":{"name":"cnpg-backup-credentials","key":"ACCESS_KEY_ID"},
                   "secretAccessKey":{"name":"cnpg-backup-credentials","key":"ACCESS_SECRET_KEY"}}}}}}'
```

**B3.** Create the B2 credentials and the rest of the backup settings. The playbook keeps the
folder from B2. If `immich-database` is missing too, this ends with an error about it. That is
expected here, carry on:

```bash
ansible-playbook playbooks/main.yaml --tags apps:garage
```

**B4.** Restore the data with part A, with `SOURCE=postgres-cluster` (the old folder). Do A2 once,
then A3 and A4 for each database:

```bash
kubectl exec -n dbs pg-restore-1 -c postgres -- psql -Atc "select datname from pg_database where not datistemplate and datname <> 'postgres'"
```

Start with `authentik` and `gitea`, since logins and ArgoCD depend on them. If A3 says a role
does not exist, that app is disabled in `main.yml` and can be skipped.

**B5.** Take a fresh backup and check that it completes (about 7 minutes):

```bash
kubectl create -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata: {generateName: postgres-cluster-manual-, namespace: dbs}
spec: {method: barmanObjectStore, cluster: {name: postgres-cluster}}
EOF
kubectl get backups.postgresql.cnpg.io -n dbs -w
```

The old folder is no longer pruned automatically. Delete it in Backblaze after a few weeks.

---

## C. Rebuild immich-database

This cluster is not created by Ansible, so this manifest is also its definition. It comes
back directly under its own name, with the data in it. The secret `cnpg-backup-credentials`
must exist in `dbs` (steps B1 to B3 create it).

`SOURCE` is the folder to restore from, `NEW` is where future backups go. They must differ.

```bash
SOURCE=immich-database
NEW=immich-database-$(date +%Y%m%d)

kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata: {name: immich-database, namespace: dbs}
spec:
  instances: 1
  imageName: ghcr.io/tensorchord/cloudnative-vectorchord:16.9-0.4.3
  storage: {size: 10Gi, storageClass: longhorn}
  postgresql: {shared_preload_libraries: ["vchord.so"]}
  bootstrap: {recovery: {source: src, database: app, owner: app}}
  backup:
    barmanObjectStore: &store
      serverName: $NEW
      destinationPath: s3://buckettest357578/postgresql
      endpointURL: https://s3.eu-central-003.backblazeb2.com
      s3Credentials:
        accessKeyId: {name: cnpg-backup-credentials, key: ACCESS_KEY_ID}
        secretAccessKey: {name: cnpg-backup-credentials, key: ACCESS_SECRET_KEY}
        region: {name: cnpg-backup-credentials, key: AWS_REGION}
      wal: {compression: gzip}
      data: {compression: gzip}
  externalClusters:
    - name: src
      barmanObjectStore:
        <<: *store
        serverName: $SOURCE
EOF
kubectl wait --for=condition=Ready clusters.postgresql.cnpg.io/immich-database -n dbs --timeout=20m
```

The password is new, and Immich reads its own copy of the secret in namespace `apps`. Refresh
that copy, then restart Immich:

```bash
kubectl get secret immich-database-app -n dbs -o json | python3 -c '
import json, sys
s = json.load(sys.stdin)
s["metadata"] = {"name": "immich-database-app", "namespace": "apps"}
print(json.dumps(s))' | kubectl apply -f -
kubectl rollout restart -n apps deploy/immich-server
```

Then turn the schedule and retention back on, and take a fresh backup as in B5 (with
`immich-database`):

```bash
ansible-playbook playbooks/main.yaml --tags apps:garage
```

This restores the Immich database only. The photos themselves are on the NAS.

---

## When something goes wrong

```bash
kubectl get pods -n dbs | grep -E 'restore|recovery'
kubectl logs -n dbs <pod-name> --all-containers | grep -iE 'error|fatal' | tail
```

| Message | Meaning |
|---|---|
| `WAL not found` / `no target backup found` | No usable backup for that time. Choose a later `TARGET_TIME` |
| `recovery ended before configured recovery target was reached` | `TARGET_TIME` is newer than the last uploaded WAL. Leave it empty |
| `Expected empty archive` | The new cluster points at an existing backup folder. Set a new `serverName` (B2) |
| `insufficient parameter settings` | Raise the named setting in `PGCONF` to the live cluster's value |

The earliest possible restore point for `postgres-cluster` is 2026-12-07 09:46 UTC.

## Practise

Run A1 to A3, then A6, every few months. It does not touch live data. Afterwards remove the copy:
`kubectl exec -n $NS $PRIMARY -c postgres -- dropdb "${DB}_restored"`
