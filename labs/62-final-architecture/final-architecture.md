# Lab 62 - Final architecture

In this file I look at the startup's Quote API setup, list what is wrong with it and propose a better version. Things I already did in my own cluster (Lab 42 and 52) are marked "done in lab". Everything else is a proposal.

## Current System Problems

1. **Database inside the app container**
   - Problem: Postgres runs in the same container as the API and writes into the container layer.
   - Consequence: if the container restarts or the Pod is recreated, all quotes are lost.
   - Fix: run Postgres separately with its own PVC (done in lab 52) and make backups outside the cluster.

2. **Only one Pod + Recreate**
   - Problem: one Pod, and on update the old Pod is stopped before the new one is ready.
   - Consequence: every update and every crash means the site is down.
   - Fix: at least 3 replicas (done in lab 42) and RollingUpdate, so old Pods stay until new ones are ready.

3. **No probes**
   - Consequence: Kubernetes sends traffic to Pods that are not ready, and a frozen app is never restarted.
   - Fix: readiness and liveness probes on /health (done in lab 42, I also tested what happens when they fail).

4. **No resource limits**
   - Consequence: one Pod can take all the CPU/RAM of the node and the database goes down with it.
   - Fix: add requests and limits to every container.

5. **Password in the manifest**
   - Consequence: anyone who can see the repo knows the DB password, and it stays in git history.
   - Fix: change the password, put it in a Secret created outside git and only reference it (done in lab 52). In real production the values come from a secret manager (Vault or the cloud provider).

6. **One node, no backup**
   - Consequence: if the VM or its disk dies, the app and all the data are gone for good.
   - Fix: several nodes, a standby database on another node, daily backups outside the cluster, and actually testing the restore.

## Production Architecture

What I would deploy:

- App Deployment with at least 3 replicas on different nodes, RollingUpdate (maxUnavailable 0, maxSurge 1), probes on /health, requests and limits. An HPA goes from 3 to 10 replicas when CPU is high.
- Service quote-app (ClusterIP, port 80 to 3000, done in lab 42) with an Ingress and HTTPS in front for users.
- PostgreSQL: one primary and one standby on another node, each with its own PVC, with replication. I would use an operator like CloudNativePG, or simply a managed database from a cloud provider. Service quote-db always points to the primary. (A single Postgres with a PVC was done in lab 52.)
- Credentials: manifests only reference the Secret quote-db-secret (done in lab 52). The real values come from a secret manager, nothing goes into git.
- 3 nodes in different zones.
- Backups: a CronJob runs pg_dump every night, plus WAL archiving, saved to object storage outside the cluster. Once a month I test a restore in a separate namespace.

What happens when something breaks:

- **An app Pod crashes:** the other replicas keep working and Kubernetes restarts or replaces it. No data is lost.
- **The database Pod crashes:** a new Pod starts with the same PVC and the data is still there. I tested this in lab 52: my quote was still there after the DB Pod was replaced. Writes fail for a few seconds.
- **A node / VM dies:** app Pods move to the other nodes and the standby database becomes the primary.
- **A disk dies or someone deletes data by mistake:** replicas don't help here, the standby copies the delete too. Only a backup brings the data back, and whatever happened after the last backup is lost.

Important: replicas give availability (the site stays up), backups give data recovery. A PVC is just a disk, not a backup. And 3 replicas on the same node still die together if that node dies.

## Diagram

"(new)" = proposed change. The rest I already had running in my cluster.

```mermaid
flowchart TB
  users["Users"] -->|"HTTPS"| ing["Ingress (new)"]
  ing --> svc["Service quote-app"]
  subgraph n1["Node 1"]
    a1["quote-app Pod"]
    db1["Postgres primary"]
    pvc1[("PVC")]
  end
  subgraph n2["Node 2 (new)"]
    a2["quote-app Pod"]
    db2["Postgres standby (new)"]
    pvc2[("PVC (new)")]
  end
  subgraph n3["Node 3 (new)"]
    a3["quote-app Pod"]
  end
  svc --> a1
  svc --> a2
  svc --> a3
  a1 --> dbsvc["Service quote-db"]
  a2 --> dbsvc
  a3 --> dbsvc
  dbsvc --> db1
  db1 --- pvc1
  db2 --- pvc2
  db1 -.->|"replication"| db2
  db1 -.->|"daily backup"| bk[("Backup storage outside the cluster (new)")]
  sec{{"Secret quote-db-secret"}} -.-> a1
  sec -.-> db1
```

## Operational Strategy

- **Scaling:** the HPA adds app Pods when CPU goes up, and the Service spreads requests between the ready Pods. The database can't scale like that: I would give it more CPU/RAM and add PgBouncer to handle connections.
- **Updates:** CI has to pass first (lab 30), then a rolling update. I watch `kubectl rollout status` and the errors. If the new version is bad: `kubectl rollout undo deployment/quote-app`. But this only brings back the old Pod template. It does not bring back database data and does not undo a schema migration. So I make a backup before a migration, and if the data is broken I restore the backup instead.
- **Detecting problems:** probes, events (Unhealthy, BackOff), and alerts on restarts, 5xx errors, slow responses, full disk and failed backup jobs.
- **Controllers:** kubelet restarts containers, Deployment/ReplicaSet recreate app Pods, the DB operator handles the database and failover, the HPA scales. None of them can bring back deleted data, a dead disk or a leaked password: for that you need backups, new infrastructure and a password change.

## Weakest Point

The database is still the weakest part. Only the primary accepts writes, so when it fails, switching to the standby takes a few seconds and some requests fail. Replication is async, so the last seconds of writes can be lost. And under heavy traffic the app scales out, but all the Pods talk to the same database, so the database breaks first (too many connections or not enough CPU).

Tradeoff: a managed database or synchronous replication would be safer, but it costs more and is slower and more complex. For a small startup I think async replication + backups is enough.
