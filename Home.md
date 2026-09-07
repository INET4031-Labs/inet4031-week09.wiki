## Week 9: End-to-End Performance Investigation

**Sprint 5 Kickoff**

> **Pre-check required.** Week 9's CPU throttling diagnosis depends on Prometheus scraping `container_cpu_cfs_throttled_periods_total`, configured in Week 5. Run the pre-check in Part 0 before proceeding. If the metric is unavailable, follow the inline fix before continuing.

### Overview

In this lab, your team loads the incident tracker with tens of thousands of synthetic records, then investigates two performance problems: a database-layer bottleneck exposed by query patterns at scale and an infrastructure-layer bottleneck caused by an intentionally low CPU limit. You will use k6 for load testing, Prometheus and Grafana for USE method diagnosis, `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)` for database-layer diagnosis, and `rate(container_cpu_cfs_throttled_periods_total[5m])` for infrastructure-layer diagnosis. The lab closes with a k6 threshold gate added to GitHub Actions. After completing this lab, you will have a performance runbook documenting both issues with measured before/after improvements and a regression gate in CI.

### Learning Objectives

- Use the USE method to identify which resource saturates first under load
- Diagnose a missing database index using `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)`
- Diagnose CPU throttling using `rate(container_cpu_cfs_throttled_periods_total[5m])`
- Add a k6 threshold gate to GitHub Actions as a permanent regression check

### Prerequisites

- Week 5 complete: Prometheus deployed with kubelet scraping verified (mandatory pre-check below)
- Week 8 complete: application has data in the database
- k6 installed from Week 5

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week09`) is instructor-provided starter/reference content for Week 9, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week09.git temp-week09
rm -rf temp-week09/.git
mkdir -p week-9
mv temp-week09/smoke-test.js temp-week09/ramped-test.js temp-week09/runbook.md week-9/
cp -r temp-week09/docs/. docs/
cp temp-week09/scripts/check-week9.sh scripts/
rm -rf temp-week09
```

> **Why remove `temp-week09/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week09`, so none of the starter files would actually show up when you check `git status`.

`week-9/smoke-test.js`, `week-9/ramped-test.js`, and `week-9/runbook.md` land in `week-9/` and are updated in place as you work through the parts below (`smoke-test.js` gains thresholds, `runbook.md` gets filled in with your measured values). They are starting points, not finished answers. You edit your existing `infrastructure/flask.tf` and `.github/workflows/ci.yml` yourself; neither is provided fresh. `docs/` merges into your repo's root-level `docs/`.

> **Why `infrastructure/flask.tf`, not `manifests/flask-deployment.yaml`?** Since Week 4, the Flask `Deployment` has been owned by OpenTofu through `infrastructure/flask.tf`. That file is the source of truth, and OpenTofu's local state tracks what the live cluster should look like. If you fix the CPU limit by editing `manifests/flask-deployment.yaml` and running `kubectl apply -f manifests/flask-deployment.yaml`, the fix will appear to work immediately and then vanish the next time anyone runs `tofu apply` (including as part of an Ansible rebuild), because OpenTofu reverts the Deployment back to whatever `infrastructure/flask.tf` says. Edit `infrastructure/flask.tf` instead, and use `tofu plan`/`tofu apply`.

---

### Part 0: Pre-Check -- Verify Week 5 Metric Is Available

**Step 0a.** Port-forward Prometheus.

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090 &
```

**Step 0b.** Query for the CPU throttling metric.

```bash
curl -s 'http://localhost:9090/api/v1/query?query=container_cpu_cfs_throttled_periods_total' \
  | python3 -c "import json,sys; d=json.load(sys.stdin); r=d['data']['result']; print(f'PASS -- {len(r)} series') if r else print('FAIL -- no data')"
```

If `PASS`: proceed to Sprint Review.

If `FAIL`: Prometheus is not scraping kubelet. Fix before continuing:

1. Check kubelet ServiceMonitor: `kubectl get servicemonitor -n monitoring`
2. If missing, re-upgrade: `helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack --namespace monitoring -f week-5/prometheus-values.yaml`
3. Wait two minutes, re-run Step 0b. If still failing, raise with your TA.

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

**Step 5.** Run the seeder script bundled into the Week 2 application image. It reads the same `DATABASE_URL` the Flask app already uses, so it runs inside the `flask` container rather than against a host-mapped port.

```bash
docker compose -f week-2/docker-compose.yml exec flask python3 seed.py --rows 50000
```

**Step 6.** Verify the row count.

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
```

Expected: approximately 50,000 rows.

---

### Part 2: Baseline Load Test

**Step 7.** Create `week-9/smoke-test.js`.

```javascript
import http from 'k6/http';
import { sleep, check } from 'k6';

export const options = {
  vus: 5,
  duration: '1m',
  thresholds: {
    'http_req_duration': ['p(95)<500'],
    'http_req_failed': ['rate<0.01'],
  },
};

export default function () {
  const res = http.get('http://localhost:8080/incidents');
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  sleep(1);
}
```

**Step 8.** Run the smoke test and record the baseline.

```bash
k6 run week-9/smoke-test.js
```

Take a screenshot of your results and add it to your Google Doc under "Week 9 Baseline."

---

### Part 3: Ramped Load Test and USE Method Diagnosis

**Step 9.** Apply an intentionally throttled CPU limit to the Flask Deployment directly with `kubectl, bypassing OpenTofu on purpose, to simulate an emergency out-of-band fix a teammate might make under pressure. This creates drift between the live cluster and `infrastructure/flask.tf` that Step 15 will diagnose and correct.

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask
  namespace: default
  labels:
    app: flask
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: flask
    spec:
      serviceAccountName: flask-app
      containers:
        - name: flask
          image: week-2-flask:latest
          envFrom:
            - secretRef:
                name: flask-credentials
          ports:
            - containerPort: 5000
          resources:
            limits:
              cpu: 100m
              memory: 256Mi
            requests:
              cpu: 100m
              memory: 128Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            runAsNonRoot: true
            runAsUser: 1000
            capabilities:
              drop: ["ALL"]
EOF
```

This manifest matches your current Deployment exactly except `resources.limits.cpu`, lowered from `500m` to `100m`, the only change that actually matters for this incident. Applying it directly with `kubectl` instead of through OpenTofu is what creates the drift Step 15 walks you through fixing.

**Step 10.** Create `week-9/ramped-test.js`.

```javascript
import http from 'k6/http';
import { sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 10 },
    { duration: '3m', target: 50 },
    { duration: '1m', target: 0 },
  ],
};

export default function () {
  http.get('http://localhost:8081/incidents');
  sleep(0.5);
}
```

**Step 11.** Run the ramped test while watching Grafana.

```bash
k6 run week-9/ramped-test.js &
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80 &
```

Watch the Flask USE Dashboard while the test runs.

**Step 12.** Query CPU throttling in Prometheus.

```bash
curl -s 'http://localhost:9090/api/v1/query?query=rate(container_cpu_cfs_throttled_periods_total%7Bcontainer%3D"flask"%7D%5B5m%5D)' \
  | python3 -m json.tool
```

Record the throttle rate value under your k3d app node and flask pod. A value above 0 confirms throttling.

**Take a screenshot of the Prometheus query showing a non-zero throttle rate before the fix. Add it to your team's Google Doc.**

**Step 12a.** Enable `pg_stat_statements` (one-time setup).
`pg_stat_statements` must be loaded when Postgres starts. Running `CREATE EXTENSION` alone is not enough and will fail at query time with `pg_stat_statements must be loaded via shared_preload_libraries`. Add the following to the `db` service in your `week-2/docker-compose.yml`:
```yaml
services:
  db:
    image: postgres:15-alpine
    command: postgres -c shared_preload_libraries=pg_stat_statements
...
```

Recreate the `db` container to pick up the new startup flag. Your seeded data survives, since it lives in the `db-data` named volume, not in the container itself:
```bash
docker compose -f week-2/docker-compose.yml up -d db
```

Then confirm it loaded:
```bash
docker compose -f week-2/docker-compose.yml exec db \ psql -U appuser -d statustracker -c "SHOW shared_preload_libraries;"
```

Expected: `pg_stat_statements`.
> **Why isn't this already in `week-2/docker-compose.yml`?** `pg_stat_statements` records every query the server runs, which has a real, permanent overhead you don't want paying from Week 2 onward. It's specific to this week's diagnosis, so it's turned on now, not by default.


**Step 13.** Diagnose the database bottleneck.

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker \
  -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;"

docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker \
  -c "SELECT query, mean_exec_time, calls FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 5;"
```

Find the slowest query. Run `EXPLAIN (ANALYZE, BUFFERS)` against it.

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker \
  -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM incidents WHERE status = 'open' ORDER BY created_at DESC LIMIT 10;"
```

Look for `Seq Scan` in the output.

**Take a screenshot of the `EXPLAIN ANALYZE` output showing `Seq Scan` (before the index). Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** You used `pg_stat_statements` to find slow queries. This extension has overhead because it records every query. Under what circumstances would you disable it in production?

---

### Part 4: Fix Both Issues and Measure Improvement

**Step 14.** Fix the database issue. Add an index.

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker \
  -c "CREATE INDEX CONCURRENTLY idx_incidents_status_created ON incidents(status, created_at DESC);"
```

Run `EXPLAIN (ANALYZE, BUFFERS)` again. Confirm `Index Scan` replaces `Seq Scan`.

**Take a screenshot of the `EXPLAIN ANALYZE` output showing `Index Scan` (after the index). Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** After adding the index, reads became index scans instead of sequential scans. Indexes consume disk space and slow down write operations. How would you decide whether the read improvement justifies the write overhead?

**Step 15.** Fix the infrastructure issue. The throttled Deployment you applied in Step 9 with `kubectl apply` drifted the live cluster away from `infrastructure/flask.tf`. Open `infrastructure/flask.tf` and confirm the `kubernetes_deployment.flask` resource's `resources.limits.cpu` value is `"500m"` (this should already be `500m` from Week 4/Week 7 -- if it was changed at some point, set it back to `500m` now). Then apply through OpenTofu, which corrects the drift and restores the 500m limit on the live Deployment:

```bash
cd infrastructure
tofu plan
tofu apply
cd ..
```

`tofu plan` should show a change to `resources.limits.cpu` (from whatever the throttled manifest set it to, back to `500m`). Do **not** fix this by editing `manifests/flask-deployment.yaml` and running `kubectl apply`.

**Discussion (add to Google Doc):** The CPU limit was set to 100m in the throttled manifest. In a real team, how would you prevent an under-resourced Deployment from being merged to main? What process or automated check would catch it?

**Step 16.** Re-run the ramped test.

```bash
k6 run week-9/ramped-test.js
```

Record: RPS, P50, P95, error rate. Compare to the Week 9 baseline.

**Take a screenshot of the k6 output after fixes showing thresholds passing. Add it to your team's Google Doc.**

**Step 17.** Query CPU throttling again.

```bash
curl -s 'http://localhost:9090/api/v1/query?query=rate(container_cpu_cfs_throttled_periods_total%7Bcontainer%3D"flask"%7D%5B5m%5D)' \
  | python3 -m json.tool
```

The throttle rate should be near zero.

**Discussion (add to Google Doc):** You found two performance problems: one at the database layer and one at the infrastructure layer. Which caused more impact to P95 response time? How do you know?

---

### Part 5: Add k6 Threshold Gate to CI

**Step 18.** Update `.github/workflows/ci.yml` with a k6 threshold check job. `smoke-test.js` targets `http://localhost:8080/incidents`, so this job needs to stand up the Week 2 Docker Compose stack on the runner itself before k6 can reach anything -- a GitHub-hosted runner (`ubuntu-latest`) has nothing listening on `localhost:8080` by default.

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

`actions/checkout@v4` already pulls `week-2/docker-compose.yml` and `week-2/app/` since they were committed to the repo in Week 2 -- no separate clone is needed. `up -d --build --wait` blocks until every service's healthcheck reports healthy (or fails the step if one never does), so the k6 step never races a still-starting stack. The `.env` file is never committed, so the runner writes its own from `.env.example` before bringing the stack up. The teardown step runs with `if: always()` so the containers and their volume are removed even if the k6 step fails the threshold gate.

The `p(95)<500` threshold in `smoke-test.js` causes this job to fail if P95 exceeds 500ms.

**Discussion (add to Google Doc):** Name a scenario where this threshold would produce a false positive (fails CI even though the application is actually fine). How would a team tune the threshold to reduce false positives?

**Step 19.** Commit all changes.

```bash
git add week-9/ infrastructure/flask.tf .github/
git commit -m "feat: load tests, fix CPU throttling and missing index, add k6 CI gate"
git push origin main
```

---

### Runbook: Write and Commit

Create `week-9/runbook.md` using the same structure as the Week 8 runbook.

```markdown
**Incident 1:** CPU throttling under load

**Symptom:** P95 response time exceeds 500ms during ramped load test. Grafana CPU saturation panel shows non-zero throttle rate.

**Root Cause:** Flask Deployment CPU limit set to 100m. At 50 VUs, the container requests more CPU than the limit allows.

**Fix:**
1. Confirm throttling: rate(container_cpu_cfs_throttled_periods_total{container="flask"}[5m]) > 0
2. Identify the limit: kubectl get deployment flask -o yaml | grep -A5 resources
3. Confirm/set cpu limit to 500m in infrastructure/flask.tf (kubernetes_deployment.flask resource)
4. Apply: cd infrastructure && tofu plan && tofu apply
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
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
```

Expected: approximately 50,000 rows.

#### Validation Check: CPU Throttle Rate Near Zero After Fix

```bash
curl -sg 'http://localhost:9090/api/v1/query?query=rate(container_cpu_cfs_throttled_periods_total{container="flask"}[5m])/rate(container_cpu_cfs_periods_total{container="flask"}[5m])' \
  | python3 -c "import json,sys; d=json.load(sys.stdin); v=float(d['data']['result'][0]['value'][1]) if d['data']['result'] else 0; print('PASS' if v < 0.01 else f'FAIL -- throttle rate {v}')"
```

Expected: `PASS`

#### Validation Check: Index Exists

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker \
  -c "\di idx_incidents_status_created"
```

Expected: one row listing `idx_incidents_status_created`.

#### Validation Check: k6 Smoke Test Passes Threshold

```bash
k6 run week-9/smoke-test.js
```

Expected: all thresholds passing in k6 output.

#### Validation Check: OpenTofu State Matches the Cluster (No Drift)

```bash
cd infrastructure
tofu plan
cd ..
```

Expected output: `No changes. Your infrastructure matches the configuration.` If `tofu plan` shows a pending change to the Flask Deployment's CPU limit, `infrastructure/flask.tf` and the live cluster have drifted apart. Fix `infrastructure/flask.tf` and re-run `tofu apply` before continuing.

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
- `infrastructure/flask.tf` confirmed/updated with the corrected CPU limit (500m)
- `.github/workflows/ci.yml` updated with a `load-test-gate` job that stands up the Week 2 stack before running k6
- `tofu plan` shows no drift (`No changes`)
- Google Doc updated with baseline vs. post-fix comparison numbers
- `./scripts/check-week9.sh` runs clean

---

### Sprint Backlog: Choosing Your Challenge Track

Starting Week 10, your team moves onto one of six independent challenge tracks. There is no shared script telling you what the next set of tickets should be, that's on your team now.

Before next week's challenge track kickoff:

**Scrum Master:**
- Confirms your team's track selection and records it in the Google Doc with a one-paragraph justification
- Opens tickets sized to your track's own scope, one per major milestone, the same way tickets have been scoped for you every week up to now

**QA:**
- Copies the qa-report skeleton format used in Weeks 1-9 into a new file for your track and fills in checklist items that match your track's actual deliverables
- Does the same for the sprint retrospective skeleton, adjusted to your track's remaining sprints

There is no single right way to break this down. Use the same judgment you've been watching this wiki apply all semester.

---