# Grubify Application Architecture

## Overview

Grubify is a food ordering web application deployed on **Azure Container Apps**. It serves as the monitored application for the SRE Agent lab — the agent investigates and remediates issues with this app.

---

## Infrastructure

| Component | Azure Service | Details |
|-----------|---------------|---------|
| **Application** | Azure Container Apps | .NET 9 Web API, port 8080, external ingress |
| **Container Environment** | Container Apps Environment | Linked to Log Analytics |
| **Logs** | Log Analytics Workspace | Console logs via `ContainerAppConsoleLogs_CL` |
| **Telemetry** | Application Insights | Request metrics, exceptions, dependencies |
| **Identity** | User-Assigned Managed Identity | Reader + Monitoring Reader + Log Analytics Reader |
| **Alerts** | Azure Monitor | Metric alerts for HTTP 5xx, log alerts for errors |

---

## Application Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/restaurants` | GET | List all restaurants |
| `/api/fooditems` | GET | List all food items / menu |
| `/api/orders` | GET | List orders |
| `/api/orders` | POST | Create a new order |
| `/api/cart/{userId}/items` | GET | Get cart items for a user |
| `/api/cart/{userId}/items` | POST | Add item to user's cart (**memory leak trigger**) |
| `/weatherforecast` | GET | Test endpoint — returns sample weather data |

---

## Fault Injection — Memory Leak via Cart API

The `/api/cart/{userId}/items` endpoint stores cart items **in memory** with no eviction policy. Rapid repeated calls cause:

- Memory working set to grow continuously
- Container to approach its 1Gi memory limit
- Eventually OOM kill → container restart → HTTP 500/503 errors
- Azure Monitor fires alerts

**Trigger:** Send rapid POST requests to `/api/cart/demo-user/items`
```bash
while true; do
  curl -X POST "https://<app-url>/api/cart/demo-user/items" \
    -H "Content-Type: application/json" \
    -d '{"foodItemId":1,"quantity":1}'
  sleep 0.5
done
```

---

## Source Code

- **GitHub repository:** [github.com/dm-chelupati/grubify](https://github.com/dm-chelupati/grubify)
- **Language:** C# / .NET 9
- **Container image:** `acrcagrubifylmm2ryqjtsmeq.azurecr.io/grubify-api:latest` (Azure Container Registry)

### Key Files

| File | Purpose |
|------|---------|
| `GrubifyApi/Program.cs` | Main application entry point |
| `GrubifyApi/Controllers/CartController.cs` | Cart API — **contains known memory leak at line 30** |
| `GrubifyApi/Controllers/RestaurantsController.cs` | Restaurant listing API |
| `GrubifyApi/Controllers/FoodItemsController.cs` | Food item / menu API |
| `GrubifyApi/Controllers/OrdersController.cs` | Order management API |
| `GrubifyApi/Dockerfile` | Container build definition |

---

## Scaling Configuration

| Setting | Value |
|---------|-------|
| Min replicas | 1 |
| Max replicas | 5 |
| CPU | 1 core |
| Memory | 2 Gi |
| Scale rule | None (no KEDA rules configured) |

> **Note:** Previous incidents reported 1Gi memory. The container was scaled up to 2Gi but the underlying memory leak code still causes OOM under sustained traffic (~100+ req/min).

---

## Monitoring & Alerting

### Log Analytics Queries

**Error logs:**
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "error" or Log_s contains "Error" or Log_s contains "500"
| summarize ErrorCount = count() by bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

**Container app console output:**
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| project TimeGenerated, Log_s, ContainerName_s
| order by TimeGenerated desc
| take 50
```

### Alert Rules

| Alert | Trigger | Severity |
|-------|---------|----------|
| HTTP 5xx errors | > 5 requests with 5xx status in 5 min | Sev3 |

A single alert keeps things clean — the SRE Agent investigates the root cause (memory leak, OOM, code bug, etc.) regardless of which symptom triggered it.

These alerts flow automatically to the SRE Agent via the managed resource group configuration.

---

## Known Failure Modes

| Failure | Symptoms | Root Cause |
|---------|----------|------------|
| Chaos mode enabled | HTTP 500 on all endpoints | Intentional fault injection via `/admin/chaos` |
| Memory pressure | Slow responses, OOM restarts | Undersized container (1Gi), memory leak in error path |
| High CPU | Request timeouts | Unthrottled request processing under load |

---

## Troubleshooting Quick Reference

1. **Check health:** `curl https://<app-url>/health`
2. **Check logs:** Use `GetContainerAppLogs` tool first (most reliable); `ContainerAppConsoleLogs_CL` in Log Analytics may be in a different workspace than the agent's default
3. **Check metrics:** Use `GetContainerAppRequestMetrics`, `GetContainerAppCpuMetrics`, `GetContainerAppMemoryMetrics` tools
4. **Restart:** Use `RestartContainerApp` tool or `az containerapp revision restart -g <rg> -n <app> --revision <rev>`
5. **Scale out:** Use `ScaleContainerApp` tool or `az containerapp update -g <rg> -n <app> --min-replicas 3`

> **Known gap:** OOM exceptions (`System.OutOfMemoryException`) crash the Kestrel request pipeline before App Insights instrumentation captures them. Always check container console logs for OOM errors — they will NOT appear in App Insights `exceptions` table.

> **Workspace note:** The agent's configured Log Analytics workspace (`law-ulurhawesqlpc`) may differ from the container app environment's workspace (`law-lmm2ryqjtsmeq`). If KQL queries return zero rows, use `GetContainerAppLogs` or query App Insights directly.
