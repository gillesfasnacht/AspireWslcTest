# AspireWslcTest — Observabilité persistante

Infrastructure de référence pour les applications .NET et, à terme, les agents Microsoft Agent Framework (MAF), sous Windows 11 avec Aspire et WSL Containers (sans Docker Desktop).

## Environnement validé

| Composant | Version |
|---|---|
| .NET (cible applicative) | 10 |
| Aspire | 17.0.0 |
| WSL Containers | 3.0.5.0 |
| OpenTelemetry Collector Contrib | 0.161.0 |
| Prometheus | 3.13.5 |
| Tempo | 3.0.5 |
| Loki | 3.7.9 |
| Grafana | 13.2.5 |

## Architecture

```mermaid
flowchart TD
    W[WebFrontend .NET] --> A[ApiService .NET]
    W --> R[Redis / cache]
    W -->|OTLP| C[OpenTelemetry Collector]
    A -->|OTLP| C
    C -->|OTLP| D[Aspire Dashboard]
    C -->|Metrics| P[Prometheus]
    C -->|Traces| T[Tempo]
    C -->|Logs| L[Loki]
    T -->|Remote Write / Exemplars| P
    P -->|Scrape| C
    G[Grafana] --> P
    G --> T
    G --> L
    P --- PV[(prometheus-data)]
    T --- TV[(tempo-data)]
    L --- LV[(loki-data)]
    G --- GV[(grafana-data)]
```

Grafana permet la navigation Prometheus → Tempo via les Exemplars, et Tempo ↔ Loki via les TraceId. Le Metrics Generator de Tempo produit les span metrics et les service graphs.

## 1. Démarrage et diagnostic WSLC

Depuis PowerShell :

```powershell
wsl --version
wsl --status
wslc version
dotnet --info
aspire --version
wslc ps -a
wslc volume ls
```

Depuis le répertoire de la solution :

```powershell
dotnet restore
dotnet run --project .\aspire-17.AppHost
```

Alternative : démarrer l'AppHost avec F5 dans Visual Studio 2026.

En cas d'erreur de démarrage WSLC `CreateFiles / E_UNEXPECTED`, vérifier les logs des ressources dans Aspire. La séquence Loki → Tempo → Prometheus, via `WaitFor`, a stabilisé les démarrages dans cet environnement. Ce constat ne démontre pas la cause de l'erreur.

## 2. Points d'accès et health checks

| Service | URL locale |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Tempo | http://localhost:3200 |
| Loki | http://localhost:3100 |
| Collector health | http://localhost:13133 |
| Collector metrics | http://localhost:8888/metrics |
| ApiService (port observé) | https://localhost:7357 |

Les ports OTLP internes du Collector sont 4317 (gRPC) et 4318 (HTTP). Vérifier les ports hôte attribués dans Aspire avant un appel direct.

```powershell
(Invoke-WebRequest 'http://localhost:3100/ready').StatusCode
(Invoke-WebRequest 'http://localhost:3200/ready').StatusCode
(Invoke-WebRequest 'http://localhost:9090/-/ready').StatusCode
Invoke-RestMethod 'http://localhost:3000/api/health'
Invoke-RestMethod 'http://localhost:13133/'
(Invoke-WebRequest 'http://localhost:8888/metrics').StatusCode
```

Résultat attendu : HTTP 200 pour les endpoints de santé, Collector disponible et Grafana opérationnel.

## 3. Rétention et stockage

| Service | Rétention / capacité | Volume | Montage |
|---|---|---|---|
| Prometheus | 15 jours | prometheus-data | /prometheus |
| Tempo | 7 jours | tempo-data | /var/tempo |
| Loki | 7 jours | loki-data | /var/loki |
| Grafana | Paramètres et dashboards | grafana-data | /var/lib/grafana |

Prometheus : tampon circulaire de 100 000 Exemplars, indépendant de la durée de rétention des métriques.

### Configuration effective

```powershell
$p = Invoke-RestMethod 'http://localhost:9090/api/v1/status/config'
$p.data.yaml -split "`n" | Select-String 'storage:|tsdb:|retention:|time:|exemplars:|max_exemplars:' -Context 0,1

$t = (Invoke-WebRequest 'http://localhost:3200/status/config').Content
$t -split "`n" | Select-String 'block_retention:' -Context 15,5

$l = (Invoke-WebRequest 'http://localhost:3100/config').Content
$l -split "`n" | Select-String 'retention_period|retention_enabled|retention_delete_delay|compaction_interval|delete_request_store'
```

Valeurs attendues : Prometheus `15d`, `max_exemplars: 100000` ; Tempo `1w` ou `168h` dans overrides, scheduler et worker ; Loki `1w`, `retention_enabled: true`.

### Paramètres de référence

Extrait Prometheus (`prometheus.yml`) :

```yaml
storage:
  tsdb:
    retention:
      time: 15d
  exemplars:
    max_exemplars: 100000
```

Arguments Prometheus dans AppHost :

```text
--web.enable-otlp-receiver
--web.enable-remote-write-receiver
--enable-feature=exemplar-storage
```

Extrait Tempo (`tempo-config.yml`) :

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

Extrait Loki (`loki-config.yaml`) :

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

Ces extraits ne remplacent pas les fichiers complets : fusionner les sections existantes. Loki utilise TSDB, schema v13, filesystem et index de 24h. Ne pas modifier la date `from` du schéma existant.

## 4. Générer de la télémétrie de test

L'endpoint de démonstration `/telemetry-test` retourne Message, TraceId et SpanId et produit trois logs applicatifs.

```powershell
$testStart = [DateTimeOffset]::UtcNow
$telemetryTests = 1..10 | ForEach-Object {
    Invoke-RestMethod 'https://localhost:7357/telemetry-test'
    Start-Sleep -Seconds 2
}
$testEnd = [DateTimeOffset]::UtcNow
$telemetryTests | Format-Table Message, TraceId, SpanId
$referenceTraceId = $telemetryTests[0].TraceId
$testStart.ToString('o')
$testEnd.ToString('o')
$referenceTraceId
```

Adapter le port HTTPS si Aspire en attribue un autre.

## 5. Requêtes essentielles dans Grafana Explore

### Prometheus — PromQL

Disponibilité des cibles :

```promql
up
```

Compteur de requêtes de test :

```promql
traces_spanmetrics_latency_count{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}
```

Latence moyenne (secondes) :

```promql
sum(rate(traces_spanmetrics_latency_sum{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}[5m]))
/
sum(rate(traces_spanmetrics_latency_count{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}[5m]))
```

P95 (secondes, estimation par interpolation des buckets classiques) :

```promql
histogram_quantile(0.95,sum by(le)(rate(traces_spanmetrics_latency_bucket{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER"}[5m])))
```

Service graph — connexions actives sur 5 minutes :

```promql
sum by(client,server,connection_type)(increase(traces_service_graph_request_total[5m])) > 0
```

### Tempo — TraceQL

```traceql
{ resource.service.name = "apiservice" && span.http.route = "/telemetry-test" }
```

Redis enrichi par OTTL :

```traceql
{ resource.service.name = "webfrontend" && span.db.system = "redis" && span.peer.service = "cache" }
```

Le mapping `peer.service=cache` suppose une seule instance Redis ciblée par la règle. Pour une trace précise, utiliser le mode Trace ID de Grafana Explore.

### Loki — LogQL

```logql
{service_name="apiservice"}
```

```logql
{service_name="apiservice"} | trace_id = "TRACE_ID"
```

Remplacer `TRACE_ID` par la valeur retournée par l'endpoint de test. Depuis Tempo, utiliser **Related Logs** ; depuis Loki, utiliser le lien de trace.

## 6. Exemplars — métriques vers traces

Dans Grafana Explore / Prometheus, sélectionner Range, Min step 5s et activer Exemplars :

```promql
traces_spanmetrics_latency_bucket{service="apiservice",http_route="/telemetry-test",span_kind="SPAN_KIND_SERVER",le="0.512"}
```

Cliquer sur un losange vert puis sur le lien Trace pour ouvrir Tempo. Le bucket est celui observé pendant les tests ; adapter `le` si les latences changent.

Vérifier directement l'API Prometheus :

```powershell
$end = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$start = $end - 900
$q = [Uri]::EscapeDataString('traces_spanmetrics_latency_bucket{service="apiservice",http_route="/telemetry-test"}')
Invoke-RestMethod "http://localhost:9090/api/v1/query_exemplars?query=$q&start=$start&end=$end" | ConvertTo-Json -Depth 20
```

```powershell
(Invoke-WebRequest 'http://localhost:9090/metrics').Content -split "`n" | Where-Object { $_ -match '^prometheus_tsdb_exemplar_' }
```

Points importants : Tempo envoie les Exemplars via Remote Write avec `send_exemplars: true`. Le nom de label observé est **`traceID`**, sensible à la casse ; configurer ce nom dans `exemplarTraceIdDestinations` de la datasource Prometheus. Loki utilise `trace_id`. Un Exemplar n'est pas garanti pour chaque requête. La navigation avec les identifiants dont les zéros initiaux sont omis n'a pas été spécifiquement validée.

## 7. Supervision interne

```powershell
(Invoke-WebRequest 'http://localhost:8888/metrics').Content -split "`n" | Where-Object { $_ -match '^otelcol_(receiver|exporter)_' }
(Invoke-WebRequest 'http://localhost:3100/metrics').Content -split "`n" | Where-Object { $_ -match '^loki_compactor_' }
```

Le dashboard Grafana 15983 (OpenTelemetry Collector) est provisionné dans le projet de référence. Vérifier les signaux acceptés, envoyés, refusés et en échec.

Si le scrape Loki est ajouté à Prometheus, la requête `{__name__=~"loki_compactor_.*"}` permet de suivre le Compactor. Un timestamp de dernier cycle réussi à zéro ne démontre pas une erreur juste après démarrage.

## 8. Test de persistance après redémarrage

1. Générer dix requêtes avec le script de test et conserver les TraceId et horodatages.
2. Dans Grafana, choisir une plage absolue couvrant le test et les délais de collecte. Vérifier trace, logs, métriques et Exemplars ; conserver un TraceId d'Exemplar.
3. Créer et sauvegarder manuellement un dashboard `Persistence Test` avec la requête `up` (non provisionné).
4. Attendre la visibilité des données, puis arrêter Aspire proprement.
5. Exécuter `wslc ps -a` et `wslc volume ls`. Ne supprimer aucun volume.
6. Redémarrer Aspire, attendre les health checks et reprendre la même plage temporelle absolue, sans générer de nouvelles requêtes de test.
7. Vérifier les huit points ci-dessous.

### Résultats du test de référence

- [x] Traces historiques Tempo
- [x] Logs historiques Loki
- [x] Métriques historiques Prometheus
- [x] Exemplars historiques
- [x] Dashboard Grafana créé manuellement
- [x] Exemplar historique → Tempo
- [x] Trace historique → Loki
- [x] Log historique → Tempo

Les huit tests ont été confirmés lors de la validation de référence. Cela démontre la persistance après arrêt/redémarrage contrôlé, pas la résistance à toutes les pannes ni la suppression effective des données expirées.

## 9. Limites et prochaines étapes

- Infrastructure locale de développement : ne pas exposer les endpoints sans authentification ni protection réseau adaptée.
- Les métriques peuvent survivre aux traces et logs ; la capacité des Exemplars peut également limiter la corrélation historique.
- La suppression effective après expiration reste à observer.
- Prochaine étape : instrumentation GenAI de MAF, tokens, latence LLM, outils MCP et workflows multi-agents. Ces fonctionnalités ne sont pas encore validées dans ce projet de référence.

## Documentation

- [Aspire](https://aspire.dev/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana Tempo](https://grafana.com/docs/tempo/latest/)
- [Grafana Loki](https://grafana.com/docs/loki/latest/)
- [Grafana](https://grafana.com/docs/grafana/latest/)
