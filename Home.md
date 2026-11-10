## Week 8: Data Observability and Backup Verification

**Sprint 4 | Due before Sprint 4 Review**

### Overview

In this lab, your team builds an automated backup pipeline for your PostgreSQL database, verifies that backups actually work under a simulated failure, and measures your recovery time against a defined target. You will deploy MinIO into your k3d cluster as an S3-compatible backup destination, back up your cluster's database with restic, automate backups using a GitHub Actions scheduled workflow, apply a retention policy, and simulate real data loss with a recovery drill. After completing this lab, you will have a working backup pipeline with a verified recovery procedure and a runbook documenting both.

### Learning Objectives

- Deploy MinIO into Kubernetes as an S3-compatible backup target
- Configure restic to back up a PostgreSQL database dump to an S3-compatible backend
- Implement a retention policy using `restic forget --prune`
- Automate backups using a GitHub Actions scheduled workflow with cron syntax
- Execute a recovery drill and measure actual RTO against a stated target

### Prerequisites

- Week 7 complete: security controls applied, CI pipeline passing
- Application is running in your k3d cluster with data in the database. Check the row count with `kubectl exec deploy/db -- psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"`. If it returns `0`, add a few incidents using the commands in "Adding sample incidents" below.
- `restic` installed on your team's VM

**Adding sample incidents.** The simplest way is to insert rows straight into the database:

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c \
  "INSERT INTO incidents (title, status, description) VALUES
   ('Login page timing out', 'investigating', 'Users report 30 second delays on sign in.'),
   ('Database failover', 'resolved', 'Replica promoted after primary crash.'),
   ('Elevated API error rate', 'monitoring', 'Error rate returned to baseline after rollback.');"
```

Run the row count command again to confirm it is no longer `0`. You can also add incidents through the application with the `curl -X POST` command from Week 2, using your Kubernetes port. Either way, `title` and `status` are required, and `id` and `created_at` fill in automatically.

> **A note on the MinIO image.** The upstream MinIO project archived its community edition, and its images (`minio/minio` and `minio/mc`) were removed from Docker Hub. Anything that tries to pull them fails with `pull access denied` or `ErrImagePull`. This lab uses `pgsty/minio`, a community-maintained fork from Pigsty that speaks the same S3 API, and it creates the backup bucket through restic itself instead of through `mc`. If you find an older guide or a snippet that uses `minio/minio` or `minio/mc`, it will not work. The Troubleshooting section at the end of this page covers the errors you are most likely to see.

### Team Port Assignments

MinIO runs inside your cluster, and you reach it from the VM with a port-forward. Like Prometheus in Week 5, each team needs its own port on the shared VM. Your MinIO port is 9300 plus your team number. Use this port everywhere this lab says `<your MinIO port>`.

| Team Number | Kubernetes Port | Prometheus Port | MinIO Port (Week 8) |
| ----------- | --------------- | --------------- | ------------------- |
| 1           | 8091            | 9091            | 9301                |
| 2           | 8092            | 9092            | 9302                |
| 3           | 8093            | 9093            | 9303                |
| 4           | 8094            | 9094            | 9304                |
| 5           | 8095            | 9095            | 9305                |
| 6           | 8096            | 9096            | 9306                |
| 7           | 8097            | 9097            | 9307                |

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week08`) is instructor-provided starter/reference content for Week 8, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week08.git temp-week08
rm -rf temp-week08/.git
mkdir -p week-8
mv temp-week08/week-8/. week-8/
cp -r temp-week08/docs/. docs/
cp temp-week08/scripts/check-week8.sh scripts/
rm -rf temp-week08
```

> **Why remove `temp-week08/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week08`, so none of the starter files would actually show up when you check `git status`.

`week-8/restic-env.sh` and `week-8/runbook.md` land in `week-8/` and still have `TODO` placeholders (your MinIO port, measured values) for you to fill in -- they are starting points, not finished answers. `week-8/minio.yaml` and `.github/workflows/backup.yml` are **not** provided -- you write them yourself in Parts 1 and 3. `docs/` merges into your repo's root-level `docs/`.

---

### Part 1: Provision MinIO

> **Background:** MinIO is an open-source, S3-compatible object storage server. Running it in your Kubernetes cluster gives you an S3 endpoint without cloud credentials. restic works identically whether the target is AWS S3 or a MinIO instance in your cluster.

**Step 1.** Create the directory for this week's files.

```bash
mkdir -p week-8
```

**Step 2.** Generate a MinIO password and a restic password, and save them to a credentials file.

```bash
echo "MINIO_ROOT_USER=backup" >> week-8/.env.backup
echo "MINIO_ROOT_PASSWORD=$(openssl rand -base64 24)" >> week-8/.env.backup
echo "RESTIC_PASSWORD=$(openssl rand -base64 24)" >> week-8/.env.backup
```

Add `week-8/.env.backup` to `.gitignore`. This file is the only copy of your restic password. If it is lost, your backups cannot be decrypted.

**Step 3.** Store the MinIO credentials in your cluster as a Secret, in a new `backup` namespace.

```bash
kubectl create namespace backup
kubectl create secret generic minio-credentials -n backup --from-env-file=week-8/.env.backup
```

> **Every teammate who runs restic needs their own copy of `.env.backup`.** The file is git-ignored, so it exists only in the clone of whoever ran Step 2. When teammates pull the repo, they get `restic-env.sh` but not `.env.backup`, and every restic command fails. Do **not** run Step 2 again to make a new one: the passwords must match the ones already stored in your cluster and used by your restic repository. Instead, once this step is done, any teammate can rebuild an identical copy from the cluster Secret, from their repo root:
>
> ```bash
> kubectl get secret minio-credentials -n backup -o go-template='{{range $k,$v := .data}}{{$k}}={{$v | base64decode}}{{"\n"}}{{end}}' > week-8/.env.backup
> chmod 600 week-8/.env.backup
> ```
>
> Check it with `cat week-8/.env.backup`: you should see `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, and `RESTIC_PASSWORD`. Each teammate also needs their own MinIO port-forward from Step 5 running in their own session.

**Step 4.** Create `week-8/minio.yaml`. It defines a PersistentVolumeClaim for MinIO's data, a Deployment that runs MinIO with a memory limit, and a Service other tools connect to.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: minio-data
  namespace: backup
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minio
  namespace: backup
  labels:
    app: minio
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: minio
  template:
    metadata:
      labels:
        app: minio
    spec:
      containers:
        - name: minio
          image: pgsty/minio:RELEASE.2026-02-14T12-00-00Z
          args: ["server", "/data"]
          envFrom:
            - secretRef:
                name: minio-credentials
          ports:
            - containerPort: 9000
          readinessProbe:
            httpGet:
              path: /minio/health/ready
              port: 9000
          resources:
            requests:
              cpu: 50m
              memory: 128Mi
            limits:
              memory: 512Mi
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: minio-data
---
apiVersion: v1
kind: Service
metadata:
  name: minio
  namespace: backup
spec:
  selector:
    app: minio
  ports:
    - port: 9000
      targetPort: 9000
```

> **Why `pgsty/minio` and not `minio/minio`?** The official `minio/minio` image no longer exists on Docker Hub, so a Deployment that references it can never start. `pgsty/minio` is a community-maintained fork (it is not affiliated with MinIO, Inc.) that keeps the same server, environment variables, and health endpoint. The version tag is pinned on purpose. With `latest`, the image your cluster runs can change underneath you, and your lab would no longer be reproducible. Pinning a specific version is a habit worth keeping for every image you deploy.

Apply it and wait for MinIO to start:

```bash
kubectl apply -f week-8/minio.yaml
kubectl get pods -n backup --watch
```

Expected: the `minio` pod shows `1/1 Running`. Press `Ctrl+C` once it does. If it shows `ErrImagePull` or `ImagePullBackOff` instead, run `kubectl describe pod -n backup -l app=minio` and read the last lines under `Events`, then see Troubleshooting.

> **Why a separate `backup` namespace?** Your Week 7 `default-deny-ingress` policy applies only to the `default` namespace. Keeping MinIO in its own namespace separates your backup target from the application it protects, and the `envFrom` line passes `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` from the Secret into the container. `RESTIC_PASSWORD` is also in that Secret, but MinIO ignores it.

**Step 5.** Open a path to MinIO from the VM. Open a new terminal window, ensure that it is SSH'd into your lab environment, and run the command below, replacing `<your MinIO port>` with the number itself, without the `< >` (for example, `9303:9000` for Team 3):

```bash
kubectl port-forward -n backup service/minio <your MinIO port>:9000
```

Type `service/minio` exactly. A misspelled resource name (for example `serve/minio`) will not forward anything. You should see `Forwarding from 127.0.0.1:<your MinIO port> -> 9000`. Leave it running in that terminal for the rest of the lab. If you see `address already in use`, an old port-forward from a previous session is still running: run `pkill -u $USER -f "kubectl port-forward"` and try again. If your SSH session drops, run this step again.

**Step 6.** Confirm MinIO answers through the port-forward. Back in your main terminal:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:<your MinIO port>/minio/health/ready
```

Expected: `200`. If you get `000` or `connection refused`, the port-forward from Step 5 is not running or is on a different port than the one you typed here. Fix that before moving on, because every restic command in Part 2 depends on it.

You do not need to create a bucket yourself. restic creates the `backups` bucket the first time you run `restic init` in Part 2.

**Discussion (add to Google Doc):** MinIO provides an S3-compatible API. If you later wanted to move backups to AWS S3, what would change in your restic configuration? What would NOT change? Your backup target (MinIO) runs inside the same k3d cluster, on the same VM, as your application - what class of failure would destroy both your application data AND your backups simultaneously? How would you redesign the backup target placement to survive that failure? Finally, the upstream MinIO community edition was archived and its images were removed while this course was running. What risk does that create for a backup target you depend on, and what would you do about it in a production environment (think version pinning, image mirroring, and choosing an alternative)?

---

### Part 2: Configure restic Backups

**Step 7.** Confirm restic is available on your team's VM.

```bash
restic version
```

If the command is not found, check with the professor or TA before continuing.

**Step 8.** Open `week-8/restic-env.sh` and set `MINIO_PORT` to your team's MinIO port. The file reads your passwords from `week-8/.env.backup`, so it contains no secrets and is safe to commit. Source this file before running any restic commands.

```bash
# Usage: source week-8/restic-env.sh
source "$(dirname "${BASH_SOURCE[0]}")/.env.backup"
export MINIO_PORT=9300   # TODO: change to your team's MinIO port
export RESTIC_REPOSITORY="s3:http://localhost:${MINIO_PORT}/backups"
export AWS_ACCESS_KEY_ID="${MINIO_ROOT_USER}"
export AWS_SECRET_ACCESS_KEY="${MINIO_ROOT_PASSWORD}"
export RESTIC_PASSWORD
```

After you save the file, load it and check the result:

```bash
source week-8/restic-env.sh
echo $RESTIC_REPOSITORY
```

Expected: `s3:http://localhost:<your MinIO port>/backups`. Your terminal keeps whatever values it loaded last, so editing the file does nothing until you `source` it again. Every new terminal also needs its own `source` before running restic.

**Step 9.** Initialize the restic repository.

```bash
source week-8/restic-env.sh
restic init
```

Expected: `created restic repository <id> at s3:http://localhost:<your MinIO port>/backups`

`restic init` also creates the `backups` bucket in MinIO if it does not exist yet, which is why there is no separate bucket-creation step. If it fails with `connection refused` and the address in the error does not match your MinIO port, your terminal is using an old value: run `source week-8/restic-env.sh` again and check `echo $RESTIC_REPOSITORY`.

**Step 10.** Take a test backup. Your database lives inside the cluster, so instead of copying its data files, you back up a `pg_dump` of the database. `pg_dump` runs inside the `db` pod, and its output streams straight into restic.

```bash
source week-8/restic-env.sh
kubectl exec deploy/db -- pg_dump -U appuser -d statustracker --clean --if-exists \
  | restic backup --stdin --stdin-filename statustracker.sql --tag postgres --tag manual
```

> **Why `pg_dump` instead of copying the data files?** Copying a running database's files can capture them halfway through a write. `pg_dump` asks Postgres for a consistent snapshot of the data, so the backup is always restorable, even while the app is running. `--clean --if-exists` makes the dump drop and recreate each table when it is restored.

**Step 11.** Verify the backup exists and contains your data.

```bash
source week-8/restic-env.sh
restic snapshots
restic dump latest /statustracker.sql | wc -l
```

Expected: a table showing one snapshot with timestamp and tags, and a line count in the dozens or more. A count of `0` means the dump was empty, usually because the `kubectl exec` part failed: run `kubectl exec deploy/db -- pg_dump -U appuser -d statustracker | head` on its own to see the error, fix it, then take the backup again.

**Take a screenshot of `restic snapshots` showing at least one snapshot. Add it to your team's Google Doc.**

**Step 12.** Apply a retention policy.

```bash
source week-8/restic-env.sh
restic forget --prune \
  --keep-daily 7 \
  --keep-weekly 4 \
  --keep-monthly 3
```

**Discussion (add to Google Doc):** The retention policy keeps 7 daily, 4 weekly, and 3 monthly snapshots. If a corruption was introduced on day 1 and went undetected until day 10, could you recover clean data? What would you change to guarantee recovery from a corruption that old?

---

### Part 3: Automated Backups via GitHub Actions

**Step 13.** Add restic credentials as GitHub Actions secrets (Settings > Secrets > Actions). Each secret's value is the actual value, not a variable name: GitHub stores exactly what you paste and does not fill in `${...}` variables. Run `cat week-8/.env.backup` to see your values.

| Secret name | Value to paste |
| ----------- | -------------- |
| `RESTIC_REPOSITORY` | `s3:http://localhost:<your MinIO port>/backups` |
| `RESTIC_PASSWORD` | the `RESTIC_PASSWORD` value from `week-8/.env.backup` |
| `AWS_ACCESS_KEY_ID` | `backup` (your `MINIO_ROOT_USER`) |
| `AWS_SECRET_ACCESS_KEY` | the `MINIO_ROOT_PASSWORD` value from `week-8/.env.backup` |

> **Why "AWS" when nothing here uses AWS?** MinIO speaks the same API as Amazon S3, and that API's credentials are named `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. restic reads those names for any S3-compatible server. Where restic actually connects is decided by `RESTIC_REPOSITORY`, which points at your MinIO, not at Amazon.

**Step 14.** Create `.github/workflows/backup.yml`.

```yaml
name: Scheduled Database Backup

on:
  schedule:
    - cron: '0 2 * * *'
  workflow_dispatch:

jobs:
  backup:
    runs-on: ubuntu-latest

    steps:
      - name: Install restic
        run: sudo apt-get install -y restic

      - name: Verify repository and prune old snapshots
        env:
          RESTIC_REPOSITORY: ${{ secrets.RESTIC_REPOSITORY }}
          RESTIC_PASSWORD: ${{ secrets.RESTIC_PASSWORD }}
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          restic snapshots
          restic forget --prune --keep-daily 7 --keep-weekly 4 --keep-monthly 3
```

**Discussion (add to Google Doc):** restic encrypts backups by default. You stored the encryption password as a GitHub Actions secret. What are the risks of this approach, and what would a production team do differently? The backup workflow runs at 02:00 UTC daily - what is your RPO based on this schedule? If the database is updated every 10 minutes, how much data is at risk in the worst case?

**Step 15.** Trigger the backup workflow manually from the Actions tab.

> **Why this workflow can't actually succeed here.** `RESTIC_REPOSITORY` points at `http://localhost:<your MinIO port>`, a port-forward to your team's private MinIO instance. GitHub-hosted runners (`runs-on: ubuntu-latest`) execute on GitHub's own cloud infrastructure, where `localhost` refers to that runner, not your machine. There is no way to reach a machine's private `localhost` from outside it. This isn't a credentials or config problem, it's a fundamental reachability limit. This is intentional on MinIO's part: it's meant to stay private and local, not exposed to the internet. In a real organization, this exact problem is why teams use a self-hosted runner (registered on infrastructure that *can* reach the private target) or run scheduled jobs from inside their own network instead of a public cloud runner. Triggering this workflow will fail at the `restic snapshots` step with a connection-refused error -- that failure is expected, not something to debug away.

**Take a screenshot of the workflow run failing at the `restic snapshots` step with a connection-refused error.** This confirms the workflow, YAML, secrets, and trigger are all correctly configured. The failure itself is the expected result given `RESTIC_REPOSITORY` points at a private, local-only address. Add the screenshot to your team's Google Doc.

---

### Part 4: Recovery Drill

This drill runs against the application in your k3d cluster. Your whole team shares that cluster, so agree on **one** person to run the drill, and let everyone know before you start: Steps 18 to 22 take the application down for the whole team until the restore is finished. Confirm it is healthy and that your MinIO port-forward from Step 5 is still running:

```bash
kubectl get pods
kubectl get pods -n backup
```

Confirm the application responds before you break anything. Replace `<your Kubernetes port>` with the number itself:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:<your Kubernetes port>/health
curl http://localhost:<your Kubernetes port>/incidents
```

Expected: `200`, then a JSON list containing your incidents. If the list is empty, add sample incidents first using the commands in the Prerequisites section. If either command fails, fix the application before starting the drill. Otherwise you won't be able to tell in Step 23 whether a problem came from the drill or was already there.

**Take a screenshot of the application returning your incidents before the drill. Add it to your team's Google Doc.**

Record how many Flask replicas you are running, so you can restore the same number in Step 22:

```bash
kubectl get deployment flask -o jsonpath='{.spec.replicas}'; echo
```

**Step 16.** Record the row count before the drill.

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
```

Record in Google Doc under "Week 8 Recovery Drill."

**Step 17.** Take a fresh pre-drill backup.

```bash
source week-8/restic-env.sh
kubectl exec deploy/db -- pg_dump -U appuser -d statustracker --clean --if-exists \
  | restic backup --stdin --stdin-filename statustracker.sql --tag postgres --tag pre-drill
```

**Step 18.** Start a timer/stopwatch to measure your RTO. Drop the incidents table.

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c "DROP TABLE incidents;"
```

**Step 19.** Verify the data is gone. Replace `<your Kubernetes port>` with the number itself.

```bash
curl http://localhost:<your Kubernetes port>/incidents
```

Expected: an error response.

**Take a screenshot of the application returning an error after `DROP TABLE`. Add it to your team's Google Doc.**

**Step 20.** Stop Flask to avoid writes during the restore.

```bash
kubectl scale deployment flask --replicas=0
```

**Step 21.** Restore the pre-drill backup. `restic dump` streams the saved SQL out of the backup, and `psql` inside the `db` pod replays it.

```bash
source week-8/restic-env.sh
restic dump --tag pre-drill latest /statustracker.sql \
  | kubectl exec -i deploy/db -- psql -U appuser -d statustracker
```

You will see a series of `DROP`, `CREATE`, `ALTER`, and `COPY` lines. A `NOTICE` that something "does not exist, skipping" is expected, because the table was already dropped.

> **Why doesn't the database need to be stopped?** In the file-based approach, Postgres's data files had to be replaced while Postgres was stopped. A SQL restore goes through Postgres itself, so the database stays running and handles the restore like any other set of queries.

**Step 22.** Restart Flask with the replica count you recorded before the drill. Import the Flask image into your cluster first, so Kubernetes finds it locally instead of trying to pull it from a registry and failing with `ErrImagePull`. Replace `team-<your team number>` with your cluster's name (run `k3d cluster list` if you are unsure) and `<your replica count>` with the number you recorded.

```bash
k3d image import week-2-flask:latest -c team-<your team number> \
  && kubectl scale deployment flask --replicas=<your replica count> \
  && kubectl rollout status deployment/flask
```

The `&&` between the commands means each one runs only if the one before it succeeded. If the import fails, check that the image exists on the VM with `docker image ls week-2-flask`. If the pods were already stuck in `ImagePullBackOff` before you imported, delete them with `kubectl delete pod -l app=flask` so the Deployment recreates them right away instead of waiting for the retry timer.

**Step 23.** Verify the data is restored.

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
curl http://localhost:<your Kubernetes port>/incidents
```

Row count should match the pre-drill value, and the application should return your incidents again.

**Take a screenshot of the application returning the correct row count after restore. Add it to your team's Google Doc.**

**Step 24.** Stop the timer/stopwatch. Record elapsed time as your measured RTO.

**Discussion (add to Google Doc):** How did your measured RTO compare to the 15-minute target? If it was over, which step took longest and what would you change?

---

### Runbook: Write and Commit

Fill in `week-8/runbook.md`. Use this exact format. Both Week 8 and Week 9 use structurally identical runbooks.

```markdown
**Incident:** Database data loss recovery

**Symptom:** Application returns errors or empty results for incident queries. Row count in incidents table drops to zero or table is missing.

**Root Cause:** Table or data deleted. Confirmed by: SELECT COUNT(*) FROM incidents returns error "relation does not exist."

**Fix:**
1. Stop Flask to prevent writes: kubectl scale deployment flask --replicas=0
2. Identify the most recent clean snapshot: restic snapshots
3. Restore the database dump: restic dump <snapshot-id> /statustracker.sql | kubectl exec -i deploy/db -- psql -U appuser -d statustracker
4. Import the Flask image and restart Flask: k3d image import week-2-flask:latest -c team-<team number> && kubectl scale deployment flask --replicas=<count>
5. Verify row count matches pre-incident count

**Measured Before/After vs. Stated Target:**
- Row count before incident: [your value]
- Row count after restore: [your value]
- RTO target: 15 minutes
- Actual RTO: [your measured time]
```

Commit on a branch and merge through a pull request. The branch protection you set up in Week 6 blocks pushing directly to `main`.

```bash
git switch -c week-8
git add week-8/ .github/workflows/backup.yml .gitignore
git commit -m "feat: add MinIO backup pipeline, restic config, and recovery runbook"
git push -u origin week-8
```

Open a pull request from `week-8` into `main` on GitHub. Wait for the `build-and-push` check to pass, then merge it. Then update your local `main`:

```bash
git switch main
git pull
```

Before committing, run `git status` and confirm `week-8/.env.backup` is **not** listed. It holds your real passwords.

---

### Storage Check

```bash
df -h
docker system df
kubectl get pvc -A
```

MinIO's data now lives in a PersistentVolumeClaim inside your cluster's node containers, so it does not appear in `docker system df`. Record all three outputs and compare to your Week 6 baseline in your Google Doc under "Week 8 Storage Check."

---

### Troubleshooting

**The `minio` pod is in `ErrImagePull` or `ImagePullBackOff`.**
Run `kubectl describe pod -n backup -l app=minio` and read the `Failed to pull image` line under `Events`.

- `pull access denied`, `repository does not exist`, or `not found`: the image name or tag is wrong. Check that `image:` in `week-8/minio.yaml` matches Step 4 exactly. The official `minio/minio` and `minio/mc` images no longer exist, so any reference to them will fail this way.
- `toomanyrequests`: Docker Hub is rate limiting the VM's shared IP address. Wait a few minutes and the pull will retry on its own.
- `i/o timeout` or a DNS error: the cluster nodes cannot reach the internet. Tell the TA.

After you correct the image, run `kubectl apply -f week-8/minio.yaml` again and watch with `kubectl get pods -n backup --watch`.

**The `flask` pods are in `ErrImagePull` or `ImagePullBackOff` after the restore.**
The Flask image only exists on your VM's Docker, not inside your cluster. Run `k3d image import week-2-flask:latest -c team-<your team number>`, then `kubectl delete pod -l app=flask` so the pods restart with the image available. Step 22 includes this import.

**`.env.backup: No such file or directory`, or `restic` says `Please specify repository location`.**
Your clone of the repo has no `week-8/.env.backup`. It is git-ignored, so it only exists in the clone of the teammate who ran Step 2, and `restic-env.sh` cannot load your passwords without it. Rebuild it from your cluster, from your repo root:

```bash
kubectl get secret minio-credentials -n backup -o go-template='{{range $k,$v := .data}}{{$k}}={{$v | base64decode}}{{"\n"}}{{end}}' > week-8/.env.backup
chmod 600 week-8/.env.backup
```

Then run `source week-8/restic-env.sh` and `echo $RESTIC_REPOSITORY` again. If the error mentions `./.env.backup`, the `source` line in your `restic-env.sh` was changed to a relative path, which only works from inside `week-8/`. Change it back to the line in Step 8: `source "$(dirname "${BASH_SOURCE[0]}")/.env.backup"`.

**`restic` says `connection refused`.**
Read the address in the error message. It shows the port restic tried.

- If the port is not your MinIO port, your terminal is using stale values. Run `source week-8/restic-env.sh`, then `echo $RESTIC_REPOSITORY` and confirm it ends in `:<your MinIO port>/backups`.
- If the port is correct, the port-forward is not running. In a second terminal run `kubectl port-forward -n backup service/minio <your MinIO port>:9000` and confirm you see `Forwarding from 127.0.0.1:<your MinIO port> -> 9000`. Check with `ss -ltn | grep <your MinIO port>`.

**`kubectl port-forward` prints an error immediately.**
Check the spelling of `service/minio`, that you are using `-n backup`, and that the pod is `1/1 Running`. If it says `address already in use`, run `pkill -u $USER -f "kubectl port-forward"` and try again.

**The application shows no incidents.**
The table is empty. Add sample incidents with the commands in the Prerequisites section, then check again with `curl http://localhost:<your Kubernetes port>/incidents`.

**`k3d cluster start` fails with `Address already in use` or a networking error.**
This is a Docker networking conflict on the shared VM. Run `k3d cluster stop <your cluster>` and then `k3d cluster start <your cluster>` once. If it persists, ask the TA before deleting anything, because deleting the cluster removes your deployed application.

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-4.md` file in the docs/ directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

> **If you did not run Part 1 yourself,** you need two things in your own session before the restic checks will work: your own copy of `week-8/.env.backup` (rebuild it from the cluster, as shown after Step 3) and your own MinIO port-forward (Step 5). The validation checks only read information, so do not run recovery drill commands such as `kubectl scale deployment flask --replicas=0` here. Your team shares one cluster, and those commands take the application down for everyone.

#### Validation Check: MinIO Is Running

```bash
kubectl get pods -n backup -l app=minio
```

Expected: one pod, `1/1 Running`.

#### Validation Check: At Least One restic Snapshot Exists

```bash
source week-8/restic-env.sh && restic snapshots
```

Expected: at least one snapshot row. This needs the MinIO port-forward from Step 5 to be running.

#### Validation Check: Recovery Drill Succeeded

Row count before the drill matches row count after recovery. Both documented in Google Doc and runbook.

#### Validation Check: Check Script Passes

```bash
chmod +x ./scripts/check-week8.sh
./scripts/check-week8.sh
```

**Take a screenshot of `./scripts/check-week8.sh` passing. Add it to your team's Google Doc.**

---

### Deliverables

- `week-8/minio.yaml` committed
- `week-8/restic-env.sh` committed (with your MinIO port, and no passwords in it)
- `.github/workflows/backup.yml` committed
- `week-8/runbook.md` committed using the required format
- Google Doc updated with recovery drill results (start time, end time, measured RTO, row count before and after)
- `./scripts/check-week8.sh` runs clean

**SCRUM Masters:** Before next week & the start of Sprint 5 with week 9's lab, fill out the sprint-4-retrospective and reflect with your team members on your team's work throughout the last two weeks in Sprint 4.

---

### Sprint Backlog: Preparing for Week 9

Before leaving today, the Scrum Master ensures the following tickets are open:

- Confirm the Week 5 Prometheus metric (container_cpu_cfs_throttled_periods_total) is still returning data before starting
- Seed the database with the Week 9 load dataset
- Run the baseline k6 smoke test and record results
- Run the ramped load test and diagnose both issues using the USE method
- Fix the CPU limit in infrastructure/flask.tf and the second identified issue, then re-measure
- Write the Week 9 runbook using the two-incident format
- Add a k6 load-test-gate job to the CI workflow
- Update Google Doc with Week 9 reflections and storage check