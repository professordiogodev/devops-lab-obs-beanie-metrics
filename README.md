<p align="center"><img src="assets/banner.svg" alt="Observability: Beanie Under the Microscope (Metrics)" width="100%"></p>

| | |
|-|-|
| **Time** | 105-120 min |
| **Cost** | free on your own machine (Docker with about 4 GB of memory) |
| **You need** | Docker with Compose v2, git, curl, Python 3 and a terminal |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=b30d6c68" width="300" alt="Prometheus scrapes gateway, orders and payments every 15 seconds and draws a rate graph from the samples"></p>

*Beanie Field Notes, issue 3: "What did we know, and when?" A short, practical newsletter from the people who keep the coffee ordering alive.*

Hello again. This week's note starts with a quiet disaster, and ends with a stack you build yourself.

Beanie runs as five containers on one host, and the only monitoring is a colleague who refreshes the page now and then. Last night the host ran out of memory, the kernel killed a container, and nobody knew until the morning shift complained. The postmortem has a hard question: *what did we know, and when?* The honest answer is nothing, because nothing was measuring.

There are three layers to measure, and they answer different questions. **The machine** (is the host healthy? CPU, memory, disk) is what **node-exporter** reports. **The containers** (who is using the memory?) is **cAdvisor**. **The application** (are customers being served? how fast?) is what Beanie itself exposes at `/metrics`. You will collect all three in **Prometheus**, show them in **Grafana** on a dashboard that is *code*, write the rules that notice trouble, and then cause the trouble yourself.

(A confession, in the spirit of every good postmortem: the colleague who "refreshes the page now and then" is a lovely person, and this is not a criticism of them. It is a criticism of a system that depends on a lovely person refreshing a page.)

Below is the full walk. Each Part ends with something you can see on a screen, because the best way to understand a monitoring stack is to break it and watch the screen change.

> [!IMPORTANT]
> **Your mission**
> - Start Beanie and look at the raw `/metrics` it exposes
> - Add Prometheus, node-exporter, cAdvisor and Grafana to Docker Compose
> - Scrape all three layers and answer questions with PromQL
> - Provision the data source and a dashboard from files
> - Write a recording rule and two alerts, then stop a service and break another
> - Tear it all down and prove it

**Time:** 105-120 min | **Cost:** free on your own machine | **You need:** Docker with Compose v2 (about 4 GB of memory for it), git, curl, Python 3 and a terminal.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Beanie, and what it says about itself

Fork this repository, clone your fork and run:

```bash
./setup.sh
docker compose -f compose.beanie.yaml up -d
curl -s localhost:8000/api/menu
curl -s localhost:8000/metrics | grep -E '^beanie_http_requests_total' | head -5
```

Run it **without** `sudo`.

`compose.beanie.yaml` is provided complete: five containers from one image, a small traffic generator, and the failure injection switched on. Read it. Look at the metric names and their **labels** (`service`, `route`, `status`). A time series is a metric name plus a unique combination of label values.

> [!NOTE]
> **Think** `beanie_http_requests_total` only ever goes up, and it resets when a container restarts. Why is the raw number almost useless for a dashboard, and what do you need to do to it?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - The monitoring stack

<p align="center"><img src="assets/gifs/recon.gif?v=3d92876d" width="640" alt="Terminal recording: starting Beanie, reading the menu and the first request counters from the gateway metrics endpoint"></p>

Write `compose.monitoring.yaml` (the comments say exactly what). Start both files together:

```bash
docker compose -f compose.beanie.yaml -f compose.monitoring.yaml up -d
docker compose -f compose.beanie.yaml -f compose.monitoring.yaml ps
```

<details>
<summary>Show two of the four services (Prometheus and Grafana); the host-level ones follow the comments in the file</summary>

Everything goes under one top-level `services:` key, and the named volumes under `volumes:`. Paths on the left of a `:` are on your machine, on the right inside the container; `:ro` means read-only:

```yaml
services:
  prometheus:
    image: prom/prometheus:v2.55.1
    restart: unless-stopped
    ports: ["9090:9090"]
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prometheus-data:/prometheus
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=6h
      - --web.enable-lifecycle        # allows the reload with curl -X POST .../-/reload

  grafana:
    image: grafana/grafana:11.3.1
    restart: unless-stopped
    ports: ["3000:3000"]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: beanie-lab
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
      - grafana-data:/var/lib/grafana

  # node-exporter and cadvisor: yours (see the comments in the file for the mounts and flags)

volumes:
  prometheus-data:
  grafana-data:
```

Because `compose.beanie.yaml` is loaded as well, the services of both files share one network: Prometheus reaches the Beanie containers by their service names (`gateway`, `menu`, ...).

</details>

Two of the services need to look at the **host** rather than at their own container: node-exporter reads the host's `/proc` and `/sys` (hence `pid: host` and the read-only mount of `/`), and cAdvisor reads the container runtime's files. That is the price of seeing the machine, and it is why such agents are a security decision.

> [!NOTE]
> **Predict** On Docker Desktop for Mac or Windows the "host" that node-exporter sees is a small Linux virtual machine, not your laptop. What does that do to the numbers? Which of the three layers is not affected?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Prometheus: scrape the three layers

Write `prometheus/prometheus.yml` (see its comments): four jobs, `beanie` with `honor_labels: true`. Reload it without restarting (`curl -X POST localhost:9090/-/reload`) and open http://localhost:9090/targets.

<details>
<summary>Show the shape of <code>prometheus.yml</code> (two jobs written, you add the other two)</summary>

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: beanie
    honor_labels: true               # keep the `service` label Beanie sets itself
    metrics_path: /metrics
    static_configs:
      - targets: ["gateway:8000", "menu:8001", "orders:8002", "payments:8003", "notifications:8004"]

  # job node (node-exporter:9100) and job cadvisor (cadvisor:8080): yours
```

Check the file before reloading: `docker compose -f compose.beanie.yaml -f compose.monitoring.yaml exec prometheus promtool check config /etc/prometheus/prometheus.yml`.

</details>

Then answer these with PromQL in the Prometheus UI. Keep the queries for your submission:

1. The five services' **request rate** per service.
2. The **share of 5xx** in the gateway's requests over 5 minutes.
3. The 95th percentile **latency** of each service (`histogram_quantile` over the `_bucket` series, summed `by (le, service)`).
4. The **host CPU busy percentage**. There is no "busy" counter: only seconds spent in each mode. Derive it from the `idle` mode.
5. The **container using the most memory** (`topk(1, container_memory_working_set_bytes{name!=""})`).

> [!NOTE]
> **Think** Query 4 uses `rate()` on a counter of CPU seconds and then subtracts from 100. Why does `rate(node_cpu_seconds_total{mode="idle"}[5m])` give a number between 0 and the number of cores, and not a percentage?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Grafana, as files

Grafana's data sources and dashboards can be created by clicking, and then they live only in a volume. Run `docker compose down -v` and they are gone. Instead, **provision** them: write `grafana/provisioning/datasources/prometheus.yml` and `grafana/provisioning/dashboards/beanie.yml` (see the comments), restart Grafana, log in at http://localhost:3000 as `admin` / `beanie-lab`, and check that the data source exists and is **read-only**.

<details>
<summary>Show the two provisioning files</summary>

`grafana/provisioning/datasources/prometheus.yml`:

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090      # the container name, not localhost
    isDefault: true
    editable: false
```

`grafana/provisioning/dashboards/beanie.yml`:

```yaml
apiVersion: 1
providers:
  - name: beanie
    folder: Beanie
    type: file
    disableDeletion: true
    options:
      path: /var/lib/grafana/dashboards     # where compose mounted ./grafana/dashboards
```

</details>

Build a dashboard with at least five panels (rate, 5xx ratio, p95 latency, host CPU busy, memory per container) in the UI, then **export it as JSON** to `grafana/dashboards/beanie.json` and restart Grafana: it must appear by itself.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Rules that notice

Write `prometheus/rules.yml`:

- a **recording rule** `beanie:gateway_error_ratio:rate5m`;
- the alert `BeanieTargetDown` (`up{job="beanie"} == 0` for 30 seconds), a cause-based alert;
- the alert `BeanieHighErrorRate` (the recorded ratio above 5% for one minute), a symptom-based alert.

<details>
<summary>Show the shape of <code>rules.yml</code></summary>

A file holds **groups**; a group holds **rules**: a `record:` rule stores the result of an expression under a new name, an `alert:` rule fires when its expression has been true for the `for:` time:

```yaml
groups:
  - name: beanie
    rules:
      - record: beanie:gateway_error_ratio:rate5m
        expr: 5xx requests per second divided by all requests per second, for the gateway, over 5 minutes
      - alert: BeanieTargetDown
        expr: up{job="beanie"} == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} is down"
      # BeanieHighErrorRate: the recorded series above 0.05 for 1m, same labels and an annotation
```

Check it before reloading: `docker compose -f compose.beanie.yaml -f compose.monitoring.yaml exec prometheus promtool check rules /etc/prometheus/rules.yml`.

</details>

Reload Prometheus and look at **Alerts**. Both should be `inactive`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Break it

1. `docker compose -f compose.beanie.yaml -f compose.monitoring.yaml stop menu`. Watch the target turn red, then the alert go `pending` and `firing`. Time it. Start menu again.
2. Make menu fail instead of vanish:

```bash
docker compose -f compose.beanie.yaml exec menu python -c \
  "import urllib.request as u;u.urlopen(u.Request('http://127.0.0.1:8001/chaos',b'{\"error_rate\":0.9}',{'Content-Type':'application/json'},method='PUT')).read()"
```

Watch the 5xx panel and the second alert. Set the error rate back to 0.

> [!NOTE]
> **Think** In step 1 the cause alert fired first; in step 2 only the symptom alert could. Which failure did the cause-based alert never see? Which of the two would you let wake someone at 3 a.m.?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 6 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=765ab8c6" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 16 of 16"></p>

```bash
./verify.sh
```

It reads Prometheus and Grafana through their APIs, checks that the data source and dashboard were **provisioned**, then stops `menu` and makes it fail, and waits for the alerts. It takes about 8 minutes. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** A target is `down`: wrong host name or port in `prometheus.yml` (inside Compose the host name is the service name). No `service` label: `honor_labels`. cAdvisor shows no containers: its mounts. Grafana shows "No data": the data source URL must be `http://prometheus:9090` (the container name, not `localhost`). The dashboard does not appear: the provider path must match where you mounted the JSON. Reload with `curl -X POST localhost:9090/-/reload`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- Add `alertmanager` to the stack and send `severity: critical` alerts to a webhook receiver of your choice.
- Add `blackbox-exporter` and probe `http://gateway:8000/readyz` from the outside. What does it see that the app's own metrics cannot?
- Use `docker compose stats` next to cAdvisor's numbers. Where do they differ and why?
- Write the SLO of the Kubernetes lab (burn rate, two windows) for this stack.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=a9faf6cc" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It stops and removes the containers, networks and volumes of the lab, the locally built image and the cloned Beanie source.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `compose.monitoring.yaml`: Prometheus, node-exporter, cAdvisor and Grafana
- `prometheus/prometheus.yml` and `prometheus/rules.yml`
- `grafana/provisioning/` and `grafana/dashboards/beanie.json`

**Questions to answer**

1. Paste the Prometheus targets (or `up`) with every target up. For each exporter, say in one sentence what it measures: the machine (node-exporter), the containers (cAdvisor), the application (Beanie itself).
2. Paste a PromQL query for the container using the most memory, one for the host CPU busy percentage (from the `idle` counter) and one for the gateway request rate. Why do you almost always wrap a counter in `rate()`?
3. Paste your two rules and say which of them is cause-based (a service is down) and which is symptom-based (customers get errors). Which would you page on?
4. You stopped `menu`. Paste how long it took for `up` to turn 0 and for the alert to fire, and from what two settings (scrape interval, `for`) that delay comes.
5. Why is your Grafana dashboard and data source provisioned from files instead of clicked together? What happens to a clicked-together dashboard when you run `docker compose down -v`?
6. cAdvisor and node-exporter need access to the host (mounts, `pid: host`). Why is that a security trade-off, and why does it behave differently on Docker Desktop for Mac or Windows?
7. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
8. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
