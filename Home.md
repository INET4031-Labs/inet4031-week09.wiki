## Week 9: End-to-End Performance Investigation

**Sprint 5 Kickoff**

> **Pre-check required.** Week 9's CPU throttling diagnosis depends on Prometheus scraping `container_cpu_cfs_throttled_periods_total`, configured in Week 5. Run the pre-check in Part 0 before proceeding. If the metric is unavailable, follow the inline fix before continuing.

### Overview

In this lab, your team loads the incident tracker with tens of thousands of synthetic records, then investigates two performance problems: a database-layer bottleneck exposed by query patterns at scale and an infrastructure-layer bottleneck caused by an intentionally low CPU limit. Everything runs against the application in your k3d cluster. You will use k6 for load testing, Prometheus queries from the command line for USE method diagnosis, `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)` for database-layer diagnosis, and `rate(container_cpu_cfs_throttled_periods_total[5m])` for infrastructure-layer diagnosis. The lab closes with a k6 threshold gate added to GitHub Actions. After completing this lab, you will have a performance runbook documenting both issues with measured before/after improvements and a regression gate in CI.

> **How this lab works:** As in Weeks 4 and 7, you change the live cluster with `kubectl` and keep `infrastructure/flask.tf` up to date, but you do **not** run `tofu plan` or `tofu apply`. Steps marked **[PREDICT ONLY]** show the command your team will run during the live rebuild. Instead of running it, write down in your team's Google Doc what you expect it to do, with one sentence of reasoning.

### Learning Objectives

- Use the USE method to identify which resource saturates first under load
- Diagnose a missing database index using `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)`
- Diagnose CPU throttling using `rate(container_cpu_cfs_throttled_periods_total[5m])`
- Add a k6 threshold gate to GitHub Actions as a permanent regression check

### Prerequisites

- Week 5 complete: Prometheus deployed with cAdvisor scraping verified (mandatory pre-check below), and `week-5/pq.sh` in your repo
- Week 8 complete: application running in your k3d cluster with data in the database
- `k6` installed on your team's VM (check with `k6 version`)
- Your team's ports from the Team Port Assignments tables in Weeks 3 and 5: your **Kubernetes port** (8090 plus your team number) and your **Prometheus port** (9090 plus your team number)

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week09`) is instructor-provided starter/reference content for Week 9, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week09.git temp-week09
rm -rf temp-week09/.git
mkdir -p week-9
cp -r temp-week09/docs/. docs/
cp temp-week09/scripts/check-week9.sh scripts/
rm -rf temp-week09
```

> **Why remove `temp-week09/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week09`, so none of the starter files would actually show up when you check `git status`.

You create `week-9/smoke-test.js`, `week-9/ramped-test.js`, and `week-9/runbook.md` yourself as you work through the parts below. You also edit your existing `manifests/db-deployment.yaml`, `infrastructure/flask.tf`, and `.github/workflows/ci.yml`; none of them is provided fresh. `docs/` merges into your repo's root-level `docs/`.

> **Why `kubectl` for the live changes, and `infrastructure/flask.tf` too?** Since Week 4, `infrastructure/flask.tf` is the source of truth for the Flask Deployment: it is what your team will apply when you rebuild the stack on an empty VM. OpenTofu has not been applied yet, so your live cluster still runs the Flask Deployment you have been changing with `kubectl` since Week 3. This week you change the live Deployment with `kubectl`, and make sure `flask.tf` describes the state you want the rebuild to produce.

---

### Part 0: Pre-Check -- Verify Week 5 Metric Is Available

**Step 0a.** Port-forward Prometheus. Open a new terminal window, ensure that it is SSH'd into your lab environment, and run the command below, replacing `<your Prometheus port>` with the number itself, without the `< >` (for example, `9093:80` for Team 3). Leave it running in that terminal for the rest of the lab.

```bash
kubectl port-forward -n monitoring service/prometheus-server <your Prometheus port>:80
```

If you see `address already in use`, an old port-forward from a previous session is still running: run `pkill -u $USER -f "kubectl port-forward"` and try again.

**Step 0b.** Query for the CPU throttling metric. In your main terminal, from your repo root:

```bash
export PROM_URL=http://localhost:<your Prometheus port>
curl -s "$PROM_URL/api/v1/query?query=container_cpu_cfs_throttled_periods_total" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); r=d['data']['result']; print(f'PASS -- {len(r)} series') if r else print('FAIL -- no data')"
```

If `PASS`: proceed to Sprint Review.

If `FAIL`: fix before continuing:

1. Check that the cAdvisor scrape job is running: `./week-5/pq.sh 'up{job="kubernetes-nodes-cadvisor"}'`. Every line should end in `-> 1`.
2. Check that Flask has a CPU limit (Week 5, Step 6a). The metric only exists for containers with one: `kubectl get deployment flask -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}'; echo` should print `500m`.
3. If the scrape job is missing, re-apply the Week 5 values: `helm upgrade prometheus prometheus-community/prometheus --version 29.35.0 --namespace monitoring -f week-5/prometheus-values.yaml`
4. Wait two minutes, re-run Step 0b. If still failing, raise with your TA.

---

### Sprint Review: Sprint 4

**Step 1.** Open the sprint board. Move all Sprint 4 items to Done.

**Step 2.** As a team, fill out the What Went Well, What Could Be Better, and What We'll Do Differently Next Sprint sections of `docs/sprint-4-retrospective.md`. The Scrum Master facilitates and records the Team Contributions table. Copy your answers into the Google Doc under "Sprint 4 Close."

- What did you contribute to Sprint 4?
- What is the most important thing the team shipped?
- What would you do differently if Sprint 4 started again?

**Step 3.** Environment checkpoint.

```bash
k3d cluster list
kubectl get pods
kubectl get pods -n monitoring
git log --oneline -5
```

**Step 4.** Assign Sprint 5 roles, open Sprint 5 issues.

---

### Part 1: Load the Database

**Step 5.** Run the seeder script from your repo, `week-2/app/seed.py`. It reads the same `DATABASE_URL` the Flask app already uses, so it runs inside a Flask pod in your cluster. From your repo root:

```bash
kubectl exec -i deploy/flask -- python3 - --rows 50000 < week-2/app/seed.py
```

This takes a minute or two and prints its progress every 2,000 rows.

> **How does this work?** `< week-2/app/seed.py` sends the script from your repo into the command, `-i` passes it through to the pod, and `python3 -` runs whatever it receives, with `--rows 50000` as the script's argument. Sending the script this way avoids a `Permission denied` error you would get by running the copy inside the image: on this VM, files you create are readable only by you, so the copy built into the image may not be readable by the user the Flask container runs as.

**Step 6.** Verify the row count.

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
```

Expected: approximately 50,000 rows, plus whatever incidents you already had.

---

### Part 2: Baseline Load Test

**Step 7.** Create `week-9/smoke-test.js`. The address comes from a `BASE_URL` setting, so the same test can run against your cluster now and against the CI runner in Part 5.

```javascript
import http from 'k6/http';
import { sleep, check } from 'k6';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  vus: 5,
  duration: '1m',
  thresholds: {
    'http_req_duration': ['p(95)<500'],
    'http_req_failed': ['rate<0.01'],
  },
};

export default function () {
  const res = http.get(`${BASE_URL}/incidents`);
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  sleep(1);
}
```

**Step 8.** Run the smoke test against your cluster and record the baseline. Replace `<your Kubernetes port>` with the number itself:

```bash
k6 run -e BASE_URL=http://localhost:<your Kubernetes port> week-9/smoke-test.js
```

Take a screenshot of your results and add it to your Google Doc under "Week 9 Baseline."

> **Reading k6's results.** k6 prints a summary when the test finishes. These are the four numbers you will record in this lab:
>
> | Measure | Line in the summary | Example |
> | ------- | ------------------- | ------- |
> | Requests per second (RPS) | `http_reqs`, the second number | `http_reqs: 2700  8.98/s` means 8.98 RPS |
> | P50 (median response time) | `http_req_duration`, the `med=` value | `med=1.59s` |
> | P95 (95% of requests were faster than this) | `http_req_duration`, the `p(95)=` value | `p(95)=6.09s` |
> | Error rate | `http_req_failed`, the percentage | `29.03%` |
>
> A threshold that fails prints `thresholds on metrics '...' have been crossed` at the end. If `http_req_failed` is close to 100%, check that `BASE_URL` uses your Kubernetes port (the app), not your Prometheus port.

---

### Part 3: Ramped Load Test and USE Method Diagnosis

**Step 9.** Lower the Flask CPU limit on purpose, directly with `kubectl`, to simulate an emergency out-of-band change a teammate might make under pressure. This creates drift between the live cluster and `infrastructure/flask.tf` that Step 15 will diagnose and correct.

```bash
kubectl set resources deployment flask -c flask --limits=cpu=100m
kubectl rollout status deployment/flask
```

Only `resources.limits.cpu` changes, from `500m` to `100m`. Everything else about your Deployment (image, ServiceAccount, SecurityContext) stays as it is. Confirm it:

```bash
kubectl get deployment flask -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}'; echo
```

Expected: `100m`.

**Step 10.** Create `week-9/ramped-test.js`.

```javascript
import http from 'k6/http';
import { sleep } from 'k6';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  stages: [
    { duration: '1m', target: 10 },
    { duration: '3m', target: 50 },
    { duration: '1m', target: 0 },
  ],
};

export default function () {
  http.get(`${BASE_URL}/incidents`);
  sleep(0.5);
}
```

**Step 11.** Run the ramped test and watch Prometheus while it runs. You need three terminals: the Prometheus port-forward from Step 0a, one for k6, and one for queries. In a second terminal, from your repo root:

```bash
k6 run -e BASE_URL=http://localhost:<your Kubernetes port> week-9/ramped-test.js
```

While it runs, in your main terminal, re-run these USE queries every 30 seconds or so. Run `export PROM_URL=http://localhost:<your Prometheus port>` again first if this is a new terminal.

```bash
./week-5/pq.sh 'sum by (pod) (rate(container_cpu_usage_seconds_total{container="flask"}[3m]))'
./week-5/pq.sh 'sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{container="flask"}[3m]))'
```

> **Why `[3m]` and not `[1m]`?** Prometheus scrapes once a minute (Week 5). `rate()` needs at least two samples inside its window, so a 1-minute window usually holds only one and returns `(no results)`. A window of three or four scrape intervals is a safe minimum.

The first is CPU utilization in cores per Flask pod. With a `100m` limit, it will flatten out near `0.1` under load. The second is saturation: how often each pod is being throttled.

When k6 finishes, record its RPS, P50, P95, and error rate (see "Reading k6's results" in Step 8) in your Google Doc under "Week 9 Ramped, Before Fix." Also check whether the Flask pods restarted during the test:

```bash
kubectl get pods -l app=flask
```

Record the `RESTARTS` count. A CPU-starved pod can fail its health check and be restarted, and the requests sent to it while it restarts fail. That shows up in k6 as a high error rate.

**Step 12.** Query CPU throttling in Prometheus.

```bash
./week-5/pq.sh 'rate(container_cpu_cfs_throttled_periods_total{container="flask"}[5m])'
```

Record the throttle rate value for each Flask pod. A value above 0 confirms throttling.

**Take a screenshot of the Prometheus query showing a non-zero throttle rate before the fix. Add it to your team's Google Doc.**

**Step 12a.** Enable `pg_stat_statements` (one-time setup).
`pg_stat_statements` must be loaded when Postgres starts. Running `CREATE EXTENSION` alone is not enough and will fail at query time with `pg_stat_statements must be loaded via shared_preload_libraries`. Open `manifests/db-deployment.yaml` and add an `args` line to the `db` container, lined up with `image:`:

```yaml
        - envFrom:
            - secretRef:
                name: db-credentials
          args: ["-c", "shared_preload_libraries=pg_stat_statements"]
          image: postgres:15-alpine
```

Postgres must restart to pick up the new startup flag. Scale it down to zero first, then apply the manifest, which brings it back with one replica:

```bash
kubectl scale deployment db --replicas=0
kubectl apply -f manifests/db-deployment.yaml
kubectl rollout status deployment/db
```

Your seeded data survives, since it lives in the `db-data` PersistentVolumeClaim, not in the pod itself. Then confirm it loaded:

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c "SHOW shared_preload_libraries;"
```

Expected: `pg_stat_statements`.

> **Why scale to zero first?** Your `db` Deployment uses `RollingUpdate` (Week 3), which starts the new pod before stopping the old one. Two Postgres servers cannot use the same data directory at once, so the new pod would crash-loop until the old one stopped. For a single-instance database, a brief planned stop is safer than a rolling restart.

> **Why isn't this already enabled?** `pg_stat_statements` records every query the server runs, which has a real, permanent overhead you don't want paying from Week 2 onward. It's specific to this week's diagnosis, so it's turned on now, not by default.

**Step 13.** Diagnose the database bottleneck.

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker \
  -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;"

kubectl exec deploy/db -- psql -U appuser -d statustracker \
  -c "SELECT query, mean_exec_time, calls FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 5;"
```

Find the slowest query. Run `EXPLAIN (ANALYZE, BUFFERS)` against it.

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker \
  -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM incidents WHERE status = 'open' ORDER BY created_at DESC LIMIT 10;"
```

Look for `Seq Scan` in the output.

**Take a screenshot of the `EXPLAIN ANALYZE` output showing `Seq Scan` (before the index). Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** You used `pg_stat_statements` to find slow queries. This extension has overhead because it records every query. Under what circumstances would you disable it in production?

---

### Part 4: Fix Both Issues and Measure Improvement

**Step 14.** Fix the database issue. Add an index.

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker \
  -c "CREATE INDEX CONCURRENTLY idx_incidents_status_created ON incidents(status, created_at DESC);"
```

Run `EXPLAIN (ANALYZE, BUFFERS)` again. Confirm `Index Scan` replaces `Seq Scan`.

**Take a screenshot of the `EXPLAIN ANALYZE` output showing `Index Scan` (after the index). Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** After adding the index, reads became index scans instead of sequential scans. Indexes consume disk space and slow down write operations. How would you decide whether the read improvement justifies the write overhead?

**Step 15.** Fix the infrastructure issue. Your Step 9 change drifted the live cluster away from `infrastructure/flask.tf`. First, open `infrastructure/flask.tf` and confirm the `kubernetes_deployment.flask` resource's `resources.limits.cpu` value is `"500m"` (it should already be `500m` from Week 4 -- if it was changed at some point, set it back to `500m` now). Then restore the live Deployment to match:

```bash
kubectl set resources deployment flask -c flask --limits=cpu=500m
kubectl rollout status deployment/flask
```

**[PREDICT ONLY]** During the live rebuild, your team will apply `flask.tf` with:

```bash
cd infrastructure
tofu plan
tofu apply
cd ..
```

Do not run it. **Predict (add to Google Doc):** Suppose you had skipped the `kubectl set resources` fix above, and the live cluster still had the `100m` limit from Step 9. When your team rebuilds the stack on an empty VM and runs `tofu apply`, what CPU limit will Flask get, and why doesn't the Step 9 change carry over? What does that tell you about making emergency fixes outside your infrastructure code?

**Discussion (add to Google Doc):** The CPU limit was lowered to 100m by a direct `kubectl` change. In a real team, how would you prevent an under-resourced Deployment from being merged to main? What process or automated check would catch it?

**Step 16.** Re-run the ramped test.

```bash
k6 run -e BASE_URL=http://localhost:<your Kubernetes port> week-9/ramped-test.js
```

Record: RPS, P50, P95, error rate, and the Flask `RESTARTS` count, the same way you did in Step 11. Compare them to your "Week 9 Ramped, Before Fix" numbers: same test, before and after the fixes.

**Take a screenshot of the k6 output after fixes showing thresholds passing. Add it to your team's Google Doc.**

**Step 17.** Query CPU throttling again.

```bash
./week-5/pq.sh 'rate(container_cpu_cfs_throttled_periods_total{container="flask"}[5m])'
```

The throttle rate should be near zero. Because the query looks back 5 minutes, wait a few minutes after the test finishes before you record it.

**Discussion (add to Google Doc):** You found two performance problems: one at the database layer and one at the infrastructure layer. Which caused more impact to P95 response time? How do you know?

---

### Part 5: Add k6 Threshold Gate to CI

**Step 18.** Update `.github/workflows/ci.yml` with a k6 threshold check job. A GitHub-hosted runner cannot reach your k3d cluster on the lab VM, so this job stands up its own temporary copy of the application with Docker Compose on the runner, tests it, and throws it away. `smoke-test.js` defaults to `http://localhost:8080`, which is exactly where the runner's copy listens, so the job does not need `-e BASE_URL`.

```yaml
  load-test-gate:
    runs-on: ubuntu-latest
    needs: build-and-push

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Write .env for the app stack
        run: cp week-2/.env.example week-2/.env

      - name: Bring up the application stack
        env:
          COMPOSE_BAKE: "false"
        run: docker compose -f week-2/docker-compose.yml up -d --build --wait

      - name: Install k6
        run: |
          curl https://github.com/grafana/k6/releases/download/v0.47.0/k6-v0.47.0-linux-amd64.tar.gz -Lo /tmp/k6.tar.gz
          tar -xzf /tmp/k6.tar.gz -C /tmp
          sudo mv /tmp/k6-v0.47.0-linux-amd64/k6 /usr/local/bin/k6

      - name: Run k6 smoke test threshold gate
        run: k6 run week-9/smoke-test.js

      - name: Tear down the application stack
        if: always()
        run: docker compose -f week-2/docker-compose.yml down -v
```

`actions/checkout@v4` already pulls `week-2/docker-compose.yml` and `week-2/app/` since they were committed to the repo in Week 2 -- no separate clone is needed. `COMPOSE_BAKE: "false"` keeps newer versions of Docker Compose from rejecting the `network: host` build setting you added in Week 2. `up -d --build --wait` blocks until every service's healthcheck reports healthy (or fails the step if one never does), so the k6 step never races a still-starting stack. The `.env` file is never committed, so the runner writes its own from `.env.example` before bringing the stack up. The teardown step runs with `if: always()` so the containers and their volume are removed even if the k6 step fails the threshold gate.

The `p(95)<500` threshold in `smoke-test.js` causes this job to fail if P95 exceeds 500ms.

> **Why Docker Compose here, when the rest of the lab uses Kubernetes?** CI needs a disposable copy of the application that it can build, test, and delete in a few minutes on a machine it doesn't control. Your Week 2 Compose file already describes exactly that. Many teams test this way in CI and deploy to Kubernetes for real.

**Discussion (add to Google Doc):** Name a scenario where this threshold would produce a false positive (fails CI even though the application is actually fine). How would a team tune the threshold to reduce false positives? The CI copy of the database starts empty, while your cluster now has 50,000 rows. What does that mean for how well this gate protects you?

**Step 19.** Commit all changes on a branch and merge them through a pull request. The branch protection you set up in Week 6 blocks pushing directly to `main`.

```bash
git switch -c week-9
git add week-9/ manifests/db-deployment.yaml infrastructure/flask.tf .github/
git commit -m "feat: load tests, fix CPU throttling and missing index, add k6 CI gate"
git push -u origin week-9
```

Open a pull request from `week-9` into `main` on GitHub. Wait for the checks to pass, then merge it. Then update your local `main`:

```bash
git switch main
git pull
```

---

### Runbook: Write and Commit

Create `week-9/runbook.md` using the same structure as the Week 8 runbook.

```markdown
**Incident 1:** CPU throttling under load

**Symptom:** P95 response time exceeds 500ms during ramped load test. Prometheus shows a non-zero CPU throttle rate for the Flask pods.

**Root Cause:** Flask Deployment CPU limit set to 100m. At 50 VUs, the container requests more CPU than the limit allows.

**Fix:**
1. Confirm throttling: rate(container_cpu_cfs_throttled_periods_total{container="flask"}[5m]) > 0
2. Identify the limit: kubectl get deployment flask -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}'
3. Restore the limit on the live cluster: kubectl set resources deployment flask -c flask --limits=cpu=500m
4. Confirm the cpu limit is 500m in infrastructure/flask.tf (kubernetes_deployment.flask resource), so a rebuild keeps it
5. Re-run load test and confirm throttle rate drops to near zero

**Measured Before/After vs. Stated Target:**
- P95 before fix: [your value]ms
- P95 after fix: [your value]ms
- CPU throttle rate before: [your value]
- CPU throttle rate after: [your value]
- Target: P95 < 500ms

---

**Incident 2:** Sequential scan on incidents table

**Symptom:** pg_stat_statements shows high mean_exec_time. EXPLAIN ANALYZE shows Seq Scan on 50,000 rows.

**Root Cause:** No index on (status, created_at). Full table scan required for every filtered/sorted query.

**Fix:**
1. Confirm: EXPLAIN (ANALYZE, BUFFERS) shows "Seq Scan on incidents"
2. Create index: CREATE INDEX CONCURRENTLY idx_incidents_status_created ON incidents(status, created_at DESC)
3. Verify: re-run EXPLAIN ANALYZE, confirm "Index Scan" appears

**Measured Before/After vs. Stated Target:**
- Mean query time before index: [your value]ms
- Mean query time after index: [your value]ms
- P95 before: [your value]ms
- P95 after: [your value]ms
- Target: P95 < 500ms
```

---

### Storage Check

```bash
df -h
docker system df
kubectl top pods
```

Record in Google Doc under "Week 9 Storage Check."

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-5.md` file in the docs/ directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: Seeded Row Count

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
```

Expected: approximately 50,000 rows.

#### Validation Check: CPU Throttle Rate Near Zero After Fix

This needs the Prometheus port-forward from Step 0a to be running, and `PROM_URL` set in your terminal.

```bash
curl -sg "$PROM_URL/api/v1/query?query=rate(container_cpu_cfs_throttled_periods_total{container=\"flask\"}[5m])/rate(container_cpu_cfs_periods_total{container=\"flask\"}[5m])" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); v=float(d['data']['result'][0]['value'][1]) if d['data']['result'] else 0; print('PASS' if v < 0.01 else f'FAIL -- throttle rate {v}')"
```

Expected: `PASS`

#### Validation Check: Index Exists

```bash
kubectl exec deploy/db -- psql -U appuser -d statustracker -c "\di idx_incidents_status_created"
```

Expected: one row listing `idx_incidents_status_created`.

#### Validation Check: k6 Smoke Test Passes Threshold

```bash
k6 run -e BASE_URL=http://localhost:<your Kubernetes port> week-9/smoke-test.js
```

Expected: all thresholds passing in k6 output.

#### Validation Check: CPU Limit Restored in the Cluster and in `flask.tf`

```bash
kubectl get deployment flask -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}'; echo
grep -n "cpu" infrastructure/flask.tf
```

Expected: `500m` from the first command, and a `cpu = "500m"` line under `limits` from the second. Do not run `tofu plan` -- your team runs it during the live rebuild.

#### Validation Check: Check Script Passes

```bash
chmod +x ./scripts/check-week9.sh
./scripts/check-week9.sh
```

**Take a screenshot of `./scripts/check-week9.sh` passing. Add it to your team's Google Doc.**

---

### Deliverables

- `week-9/smoke-test.js` and `week-9/ramped-test.js` committed
- `week-9/runbook.md` committed using the two-incident format
- `manifests/db-deployment.yaml` updated with the `pg_stat_statements` startup flag
- `infrastructure/flask.tf` confirmed with the corrected CPU limit (500m), and the live Deployment restored to 500m
- `.github/workflows/ci.yml` updated with a `load-test-gate` job that stands up the Week 2 stack on the runner before running k6
- Prediction for the **[PREDICT ONLY]** step (Step 15) in Google Doc
- Google Doc updated with baseline vs. post-fix comparison numbers
- `./scripts/check-week9.sh` runs clean

---

### Sprint Backlog: Choosing Your Challenge Track

Starting Week 10, your team moves onto one of five independent challenge tracks. There is no shared script telling you what the next set of tickets should be, that's on your team now.

Before next week's challenge track kickoff:

**Scrum Master:**
- Confirms your team's track selection and records it in the Google Doc with a one-paragraph justification
- Opens tickets sized to your track's own scope, one per major milestone, the same way tickets have been scoped for you every week up to now

**QA:**
- Copies the qa-report skeleton format used in Weeks 1-9 into a new file for your track and fills in checklist items that match your track's actual deliverables
- Does the same for the sprint retrospective skeleton, adjusted to your track's remaining sprints

There is no single right way to break this down. Use the same judgment you've been watching this wiki apply all semester.
