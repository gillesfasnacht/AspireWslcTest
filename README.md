# AspireWslcTest — Persistent Observability with Aspire and WSL Containers

![.NET](https://img.shields.io/badge/.NET-10-512BD4) ![Aspire](https://img.shields.io/badge/Aspire-17.0.1-512BD4) ![WSL%20Containers](https://img.shields.io/badge/WSL%20Containers-3.0.5.0-0078D4) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-OTLP-blue)

A reusable .NET solution template and reference implementation for persistent observability on Windows 11 using Aspire and WSL Containers (WSLC), without requiring Docker Desktop.

Create a new application with a preconfigured telemetry pipeline, persistent storage, Grafana dashboards and cross-signal correlation. The sample includes a Blazor frontend, an ASP.NET Core API and Redis. Microsoft Agent Framework (MAF) integration is a future extension, not a current dependency.

> **Scope:** local development and experimentation, not a hardened production deployment.

## Contents

- [Quick start](#quick-start)
- [Generate a new solution](#generate-a-new-solution)
- [Architecture](#architecture)
- [Versions and prerequisites](#versions-and-prerequisites)
- [Repository structure](#repository-structure)
- [Startup and health checks](#startup-and-health-checks)
- [Telemetry pipeline](#telemetry-pipeline)
- [Grafana provisioning](#grafana-provisioning)
- [Storage and retention](#storage-and-retention)
- [Generate and explore telemetry](#generate-and-explore-telemetry)
- [Exemplars and correlation](#exemplars-and-correlation)
- [Internal monitoring](#internal-monitoring)
- [Persistence validation](#persistence-validation)
- [Troubleshooting](#troubleshooting)
- [Security and limitations](#security-and-limitations)
- [Roadmap](#roadmap)

## Quick start

With the prerequisites installed, run in PowerShell:

```powershell
git clone https://github.com/gillesfasnacht/AspireWslcTest.git
Set-Location AspireWslcTest
dotnet build .\AspireWslcTest.slnx
aspire run
```

Open the Aspire Dashboard using the URL printed by the CLI. Wait for the resources to become healthy, then open [Grafana](http://localhost:3000). The reference checkout retains its original named volumes.

Alternatively, open the solution in Visual Studio 2026 and run the AppHost with F5, or execute `dotnet run --project .\AspireWslcTest.AppHost`.

## Generate a new solution

From the cloned repository root:

```powershell
dotnet new install .
dotnet new list aspire-observability
dotnet new aspire-observability -n InvoiceAI -o ..\InvoiceAI
Set-Location ..\InvoiceAI
dotnet build .\InvoiceAI.slnx
aspire run
```

Use a name consisting of letters and digits, beginning with a letter. The output is a sibling directory, not a subdirectory of the template checkout.

```text
InvoiceAI/
  InvoiceAI.AppHost/
  InvoiceAI.ApiService/
  InvoiceAI.ServiceDefaults/
  InvoiceAI.Web/
  InvoiceAI.slnx
  aspire.config.json
  nuget.config
  README.md
```

The template replaces the source name in project paths, source files and solution metadata, regenerates the AppHost UserSecretsId, and inserts a stable GUID for persistent volume names. The template configuration and TEMPLATE.md are not part of the generated application. Explicit exclusions cover Git metadata, IDE state, test results, environment files and selected certificate formats. Do not store credentials in the template source.

Check the generated identifier:

```powershell
Get-Content .\InvoiceAI.AppHost\AppHost.cs | Select-String 'generatedVolumeId'
```

Expect a 32-character hexadecimal GUID instead of the template marker. Each generated solution has its own four observability volumes, using `aspire-<id>-` as a prefix. The ID remains unchanged on restart. The Loki initializer and Loki share the same volume. The reference checkout uses unprefixed volume names.

**Data isolation is not port isolation.** Stop another instance before running the generated stack on the same machine. The fixed host ports are unchanged. Generated solutions are independent copies, not automatically updated when the template changes.

### Maintain the installed template

From the original template checkout:

```powershell
git switch main
git pull origin main
dotnet new uninstall
```

If a reinstall is needed, use the exact installed path listed by the uninstall command:

```powershell
$templatePath = (Get-Location).Path
dotnet new uninstall $templatePath
dotnet new install $templatePath
```

To remove the template, run only the uninstall command. This does not remove previously generated solutions or their volumes. See the [template installation documentation](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new-install).

## Architecture

```mermaid
flowchart LR
    subgraph Host[Windows host]
        W[Blazor Web]
        A[ASP.NET Core API]
        D[Aspire Dashboard]
        W --> A
    end
    subgraph WSLC[WSL Containers]
        R[Redis]
        C[OTel Collector]
        P[Prometheus]
        T[Tempo]
        L[Loki]
        G[Grafana]
        C -->|Metrics OTLP| P
        C -->|Traces OTLP| T
        C -->|Logs OTLP| L
        T -->|Remote Write and exemplars| P
        P -->|Scrape internal metrics| C
        G --> P
        G --> T
        G --> L
        P --- PV[(Metrics volume)]
        T --- TV[(Traces volume)]
        L --- LV[(Logs volume)]
        G --- GV[(Grafana volume)]
    end
    W --> R
    W -->|OTLP| C
    A -->|OTLP| C
    C -->|All three signals| D
```

Aspire orchestrates resources, service discovery, endpoints and startup dependencies. The Collector receives and routes telemetry. Aspire Dashboard provides development-time visibility, while the persistent backends retain telemetry across controlled restarts. Grafana queries these backends rather than storing the telemetry itself.

## Versions and prerequisites

| Component | Validated version |
|---|---|
| Windows | Windows 11 |
| .NET target framework | net10.0 |
| Aspire CLI and hosting packages | 17.0.0 |
| WSL Containers | 3.0.5.0 |
| OpenTelemetry Collector Contrib | 0.161.0 |
| Prometheus | 3.13.5 |
| Tempo | 3.0.5 |
| Loki | 3.7.9 |
| Grafana | 13.2.5 |

Install Git, a .NET SDK supporting net10.0, Aspire CLI 17 and a working WSL Containers runtime. Visual Studio 2026 is optional. Configure the Aspire environment to use WSLC. This repository assumes that the runtime is already installed and operational; it does not install WSLC.

```powershell
wsl --version
wsl --status
wslc version
dotnet --info
aspire --version
wslc ps -a
wslc volume ls
```

## Repository structure

<<<<<<< HEAD
```text
AspireWslcTest/
  .template.config/template.json
  AspireWslcTest.AppHost/
    AppHost.cs
    OpenTelemetryCollector/
    config/
      loki/loki-config.yml
      tempo/tempo-config.yml
      prometheus/prometheus.yml
      otelcollector/otel-config.yml
      grafana/
        grafana.ini
        datasource.yml
        dashboard.yml
        dashboard/
  AspireWslcTest.ApiService/
  AspireWslcTest.ServiceDefaults/
  AspireWslcTest.Web/
  AspireWslcTest.slnx
  aspire.config.json
  TEMPLATE.md
  README.md
=======
```powershell
dotnet restore
dotnet run --project .\AspireWslcTest.AppHost
>>>>>>> origin/main
```

| Project | Responsibility |
|---|---|
| AppHost | Orchestration, containers, volumes, health checks and configuration mounts |
| ApiService | ASP.NET Core API and telemetry test endpoint |
| Web | Sample frontend and Redis-backed application interactions |
| ServiceDefaults | Shared service configuration and OpenTelemetry instrumentation |

## Startup and health checks

The AppHost initializes the Loki volume with an Azure Linux container running `chown 10001:10001 /var/loki`, then waits for completion before starting Loki. Tempo waits for Loki, Prometheus waits for Tempo, and the Collector waits for all three. Grafana waits for the Collector, Tempo and Prometheus. The API waits for the Collector; the frontend waits for the API and Redis.

| Service | Aspire host endpoint | Health path |
|---|---|---|
| Grafana | http://localhost:3000 | /api/health |
| Prometheus | http://localhost:9090 | /-/ready |
| Tempo | http://localhost:3200 | /ready |
| Loki | http://localhost:3100 | /ready |
| Collector health | http://localhost:13133 | / |
| Collector metrics | http://localhost:8888 | /metrics |
| ApiService | https://localhost:7357 (observed) | /health |

Use the actual API URL shown in Aspire. The Collector receives OTLP gRPC on container port 4317 and OTLP HTTP on 4318; host mappings can be dynamic.

```powershell
(Invoke-WebRequest 'http://localhost:3100/ready').StatusCode
(Invoke-WebRequest 'http://localhost:3200/ready').StatusCode
(Invoke-WebRequest 'http://localhost:9090/-/ready').StatusCode
Invoke-RestMethod 'http://localhost:3000/api/health'
Invoke-RestMethod 'http://localhost:13133/'
(Invoke-WebRequest 'http://localhost:8888/metrics').StatusCode
```

Expected: HTTP 200, Grafana `database: ok`, Collector `Server available`. A running container is not necessarily ready to serve requests.

## Telemetry pipeline

The custom Collector integration redirects application OTLP export to the Collector and forwards all signals to the Aspire Dashboard as well as their dedicated backends.

| Signal | Collector exporter | Destination |
|---|---|---|
| All | otlp_grpc/aspire | Aspire endpoint supplied through environment |
| Traces | otlp_http/traces | http://tempo:4318 |
| Logs | otlp_http/logs | http://loki:3100/otlp |
| Metrics | otlp_http/metrics | http://prometheus:9090/api/v1/otlp |

The traces pipeline also applies an OTTL transformation:

```yaml
processors:
  transform/service_names:
    error_mode: ignore
    trace_statements:
      - context: span
        statements:
          - set(attributes["peer.service"], "cache") where attributes["db.system"] == "redis" and attributes["peer.service"] == nil
```

This labels Redis client spans as `cache` instead of an ambiguous `localhost` in service graphs. Adapt the rule if multiple Redis instances are introduced. Tempo generates span metrics and service graphs and writes them to Prometheus with `send_exemplars: true`. Configured dimensions include HTTP method, route, response status and service version. These are separate from application metrics emitted directly through OTLP.

## Grafana provisioning

Data sources are provisioned automatically from `config/grafana/datasource.yml`: Prometheus (default), Loki and Tempo. Their stable UIDs allow correlation links to work without manual setup. The AppHost also mounts four dashboard definitions:

| File | Purpose |
|---|---|
| ASP.NET-Core.json | ASP.NET Core monitoring |
| ASP.NET-Core-Endpoint.json | Endpoint monitoring |
| ASP.NET-Core-Logs.json | Application logs |
| opentelemetry-collector_rev31.json | Collector monitoring (dashboard 15983) |

The provisioning configuration is separate from the Grafana database. Manually created dashboards are stored in the Grafana volume; changes to provisioned dashboards should also be saved to their source JSON if they must be reproducible.

## Storage and retention

| Backend | Configured retention/capacity | Reference volume | Mount |
|---|---|---|---|
| Prometheus | 15 days | prometheus-data | /prometheus |
| Tempo | 7 days | tempo-data | /var/tempo |
| Loki | 7 days | loki-data | /var/loki |
| Grafana | Database and dashboards | grafana-data | /var/lib/grafana |

<<<<<<< HEAD
Generated volume names have the stable `aspire-<id>-` prefix. Verify with `wslc volume ls`. Redis persistence is not part of this four-volume guarantee.
=======
In a solution generated from the template, each of these volume names has the same unique `aspire-<id>-` prefix. The reference checkout continues to use the names shown above. Stop any other instance before starting this one: the template isolates data, not the fixed host ports.

Prometheus stores up to 100,000 exemplars in a ring buffer with its own capacity limit, independent of the metrics retention period.
>>>>>>> origin/main

Prometheus exemplars have a separate ring buffer capacity of 100,000, not a guaranteed 15-day lifetime. Retention is configured, but actual expiry deletion has not been validated. Do not delete volumes during normal shutdown.

### Configuration excerpts

Prometheus (`prometheus.yml`):

```yaml
storage:
  tsdb:
    retention:
      time: 15d
  exemplars:
    max_exemplars: 100000
```

AppHost flags: `--web.enable-otlp-receiver`, `--web.enable-remote-write-receiver`, `--enable-feature=exemplar-storage`.

Tempo (`tempo-config.yml`):

```yaml
backend_scheduler:
  provider:
    retention:
      interval: 1h
    compaction:
      compaction:
        compaction_window: 1h
        max_block_bytes: 100_000_000
        block_retention: 168h
        compacted_block_retention: 1h
backend_worker:
  compaction:
    compaction_window: 1h
    max_block_bytes: 100_000_000
    block_retention: 168h
    compacted_block_retention: 1h
overrides:
  defaults:
    compaction:
      block_retention: 168h
      compaction_window: 1h
    metrics_generator:
      processors: [service-graphs, span-metrics]
      generate_native_histograms: both
```

Loki (`loki-config.yml`):

```yaml
limits_config:
  retention_period: 168h
compactor:
  working_directory: /var/loki/compactor
  compaction_interval: 10m
  retention_enabled: true
  retention_delete_delay: 2h
  delete_request_store: filesystem
```

These are excerpts, not complete replacement files. Loki uses TSDB, schema v13, filesystem storage and a 24-hour index period. Preserve the existing schema start date.

### Inspect effective configuration

```powershell
$p = Invoke-RestMethod 'http://localhost:9090/api/v1/status/config'
$p.data.yaml -split "`n" | Select-String 'storage:|retention:|time:|max_exemplars:' -Context 0,1
$t = (Invoke-WebRequest 'http://localhost:3200/status/config').Content
$t -split "`n" | Select-String 'block_retention:' -Context 3,3
$l = (Invoke-WebRequest 'http://localhost:3100/config').Content
$l -split "`n" | Select-String 'retention_period|retention_enabled|retention_delete_delay|compaction_interval|delete_request_store'
```

## Generate and explore telemetry

The sample endpoint emits three log messages and returns a trace ID and span ID. Use the actual API port from Aspire if it differs from 7357.

```powershell
$api = 'https://localhost:7357'
$testStart = [DateTimeOffset]::UtcNow
$telemetryTests = 1..10 | ForEach-Object {
    Invoke-RestMethod "$api/telemetry-test"
    Start-Sleep -Seconds 2
}
$testEnd = [DateTimeOffset]::UtcNow
$telemetryTests | Format-Table Message, TraceId, SpanId
$referenceTraceId = $telemetryTests[0].TraceId
$testStart.ToLocalTime().ToString('o')
$testEnd.ToLocalTime().ToString('o')
$referenceTraceId
```

Open [Grafana Explore](http://localhost:3000/explore). Use a time range covering the test and export delays.

### Prometheus — PromQL

Scrape target availability (not a health check of every application):

```promql
up
```

Cumulative request observations:

```promql
traces_spanmetrics_latency_count{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}
```

Mean latency in seconds:

```promql
sum(rate(traces_spanmetrics_latency_sum{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}[5m]))
/
sum(rate(traces_spanmetrics_latency_count{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}[5m]))
```

Estimated P95 latency in seconds:

```promql
histogram_quantile(0.95,sum by(le)(rate(traces_spanmetrics_latency_bucket{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}[5m])))
```

Classic histogram quantiles interpolate within buckets and can differ from actual observed latency. A rate query can return no data or NaN when there is no recent traffic. Long-lived SignalR/WebSocket connections should be analyzed separately from ordinary HTTP request latency.

Active service graph connections:

```promql
sum by(client,server,connection_type)(increase(traces_service_graph_request_total[5m])) > 0
```

### Tempo — TraceQL

```traceql
{ resource.service.name = "apiservice" && span.http.route = "/telemetry-test" }
```

```traceql
{ resource.service.name = "webfrontend" && span.db.system = "redis" && span.peer.service = "cache" }
```

For an exact trace, use Trace ID mode and paste `$referenceTraceId`.

### Loki — LogQL

```logql
{service_name="apiservice"}
```

```logql
{service_name="apiservice"} | trace_id = "TRACE_ID"
```

Replace `TRACE_ID` with the returned identifier. Expect three test log entries. Select Related Logs from Tempo, or follow the trace link from Loki.

## Exemplars and correlation

```mermaid
flowchart LR
    P[Prometheus metric] -->|Exemplar traceID| T[Tempo trace]
    T -->|Related logs| L[Loki logs]
    L -->|trace_id| T
```

An exemplar associates a metric observation with a trace identifier. It is not a trace itself, and not every observation necessarily has an exemplar.

In Grafana Explore, select Prometheus and use:

```promql
traces_spanmetrics_latency_bucket{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER",le="0.512"}
```

Set the range to Last 15 minutes (or the absolute test range), Type to Range, Min step to 5s and **Exemplars to true** in Options. Run the query. Click a green diamond and follow its Trace link. The bucket is cumulative; its plotted count is not the exemplar's latency. Adjust the bucket if request latency changes.

If no diamonds appear, query Prometheus directly:

```powershell
$end = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$start = $end - 900
$q = [Uri]::EscapeDataString('traces_spanmetrics_latency_bucket{service="apiservice",http_route="/telemetry-test"}')
Invoke-RestMethod "http://localhost:9090/api/v1/query_exemplars?query=$q&start=$start&end=$end" | ConvertTo-Json -Depth 20
```

For historical tests, use `$testStart.AddMinutes(-1).ToUnixTimeSeconds()` and `$testEnd.AddMinutes(2).ToUnixTimeSeconds()` as the bounds instead.

```powershell
(Invoke-WebRequest 'http://localhost:9090/metrics').Content -split "`n" | Where-Object { $_ -match '^prometheus_tsdb_exemplar_' }
```

Verify the exemplar storage flag, configured capacity, Tempo Remote Write and `send_exemplars: true` if the API returns no exemplars. The observed exemplar label is `traceID` (case-sensitive); Loki uses `trace_id`. The provisioned data source supports correlation links. Navigation for exemplar trace IDs with omitted leading zeros remains unverified.

## Internal monitoring

Prometheus scrapes its own metrics and the Collector's internal metrics. The provisioned Collector dashboard helps monitor accepted, sent and refused telemetry and export failures.

```powershell
(Invoke-WebRequest 'http://localhost:8888/metrics').Content -split "`n" | Where-Object { $_ -match '^otelcol_(receiver|exporter)_' }
(Invoke-WebRequest 'http://localhost:3100/metrics').Content -split "`n" | Where-Object { $_ -match '^loki_compactor_' }
```

Example Collector queries:

```promql
sum by(exporter)(rate(otelcol_exporter_sent_spans[5m]))
```

```promql
sum by(exporter)(rate(otelcol_exporter_sent_log_records[5m]))
```

```promql
sum by(exporter)(rate(otelcol_exporter_sent_metric_points[5m]))
```

Loki compactor metrics are available directly from Loki; add a Prometheus scrape job if historical monitoring of those metrics is required. A zero last-successful-run timestamp just after startup does not by itself establish a compactor failure.

## Persistence validation

1. Generate test telemetry and record the time range and trace IDs.
2. Verify traces, logs, metrics and exemplars before shutdown. Save an exemplar trace ID.
3. Create and save a manual Grafana dashboard named `Persistence Test` with an `up` panel.
4. Stop Aspire cleanly with Ctrl+C or stop debugging in Visual Studio.
5. Run `wslc ps -a` and `wslc volume ls`. Keep the volumes intact.
6. Restart Aspire and wait for health checks. Do not generate new requests yet.
7. Select the same absolute time range in Grafana (allow for export delays and timezone differences).
8. Verify historical telemetry, the dashboard and all three correlation directions.

### Validation results

| Check | Reference project | Generated InvoiceAI |
|---|---|---|
| Template install, rename and build | Not applicable | Passed |
| Startup and health checks | Passed | Passed |
| Four persistent volumes | Passed | Passed, unique prefix |
| Traces, logs and metrics | Passed | Passed |
| Exemplars before restart | Passed | Passed |
| Historical traces, logs and metrics | Passed | Queries reported successful |
| Historical exemplars after restart | Passed | Not separately confirmed |
| Manual Grafana dashboard after restart | Passed | Not separately confirmed |
| All historical correlation directions | Passed | Not separately confirmed |

The reference project passed all eight historical persistence checks. The generated solution was tested manually on December 4–5, 2026. These are local functional tests, not automated CI results or evidence of crash recovery, backup restoration or production readiness.

## Troubleshooting

| Symptom | Action |
|---|---|
| `CreateFiles / E_UNEXPECTED` | Inspect Aspire resource logs. Sequential Loki → Tempo → Prometheus startup improved reliability in the validated environment; root cause remains undetermined. |
| Grafana `ResponseEnded` during startup | Wait for readiness and retry `/api/health`. Check the container logs if it persists. |
| Port already in use | Stop other stacks or explicitly reconfigure conflicting host endpoints. |
| No exemplars in Grafana | Enable Exemplars in Explore Options, choose Range, check the bucket and time window, then query the API directly. |
| No historical data | Check absolute time range, timezone, volume prefix and retention. |
| Template install warns about an unrelated missing package | Check installed templates with `dotnet new uninstall`; distinguish warnings from failure of this template installation. |
| Loki permission failure | Inspect the storage initializer and shared volume; do not delete the volume as a first step. |

```powershell
wslc ps -a
wslc volume ls
wslc logs --tail 100 <container-name>
```

Replace `<container-name>` with the actual name from `wslc ps -a`. Aspire exposes stable host endpoints through its proxy, while WSLC may map the same container to a different dynamic host port on each run. For diagnosis, use the mapping reported by `wslc ps`; for regular access, prefer the Aspire endpoint.

## Security and limitations

- Local development only: Grafana is currently run as root as a WSLC permission workaround; Loki authentication is disabled, and the Collector's Aspire TLS verification is relaxed for development.
- Grafana configuration contains default credentials and a static signing key. Replace these with secure settings before any shared deployment. Do not publish real credentials or sensitive telemetry.
- Use authentication, TLS, network restrictions, least privilege and appropriate secret management before exposing endpoints.
- No HA, disaster recovery, backup restoration or actual expiry deletion validation is claimed.
- Retention periods differ across backends; a metric or exemplar may outlive its corresponding trace or logs.
- Native histogram generation is configured, but native histogram queries have not been independently validated.
- The Redis peer-service transformation assumes one Redis target. Avoid high-cardinality metric labels such as trace IDs or conversation IDs.
- The Tempo metrics generator still uses the reference group label `aspire-17`; it is not a per-solution identifier.

## Roadmap

- Automate template generation, build and integration smoke tests.
- Parameterize host ports, retention and optional components.
- Validate actual retention cleanup and native histogram queries.
- Extract reusable hosting extensions and evaluate a NuGet package for centralized maintenance.
- Add a separate GenAI sample using Microsoft Agent Framework, LLM and MCP telemetry: token usage, model latency, cache behavior, tool calls and agent workflows. These are planned capabilities, not implemented features of this reference stack.

## Documentation

- [Aspire](https://aspire.dev/)
- [.NET custom templates](https://learn.microsoft.com/en-us/dotnet/core/tools/custom-templates)
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana Tempo](https://grafana.com/docs/tempo/latest/)
- [Grafana Loki](https://grafana.com/docs/loki/latest/)
- [Grafana](https://grafana.com/docs/grafana/latest/)
