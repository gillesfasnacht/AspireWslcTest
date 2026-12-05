# Generate a solution from this repository

From this repository’s root in PowerShell, with .NET 10 SDK and Aspire CLI 17 installed:

```powershell
dotnet new install .
dotnet new aspire-observability -n InvoiceAI -o ..\InvoiceAI
Set-Location ..\InvoiceAI
dotnet build .\InvoiceAI.slnx
aspire run
```

Use a solution name made of letters and digits, starting with a letter (for example, `InvoiceAI`).

Each generation gets its own AppHost development secret store and unique persistent volumes for Loki, Tempo, Prometheus, and Grafana. Loki and its storage initializer still use the same volume within the generated solution. The reference project keeps its original volumes, so its existing data remains accessible. Host ports are unchanged: stop the reference stack or another generated instance before starting this one on the same machine.

On Windows with WSL Containers, verify that the AppHost resources become healthy, then call `/telemetry-test` at the ApiService URL shown in the Aspire dashboard. Use the generated README to check the resulting trace, logs, metrics, and exemplars. Use `wslc volume ls` to confirm that the generated stack uses prefixed volumes. Restart it and verify that it can still read its own data.

Run `dotnet new uninstall` to list installed templates and their uninstall commands.
