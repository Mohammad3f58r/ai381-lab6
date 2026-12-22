# COST.md · AI381 churn API (starter example)

Approximate list prices in USD for West Europe, rounded for teaching. Re-check the Azure pricing
calculator before you quote a number: prices and free grants change.

## Lab 3 and 4: Azure Container Apps (consumption plan, scale to zero)

| Item | Usage in a teaching week | Cost |
|---|---|---|
| churn-api, 0.5 vCPU / 1 GiB, about 5 active hours per week | about 9,000 vCPU-seconds and 18,000 GiB-seconds | inside the monthly free grant (180,000 vCPU-s, 360,000 GiB-s, 2M requests) |
| Log Analytics, 30-day retention | under 0.5 GB per month | about $1 |
| Storage account for Terraform state | a few KB | under $0.10 |
| **Total per month** | | **about $1** |

## Lab 5: the same deployment on AKS (estimate only: students do not create AKS)

| Item | Choice | Approximate monthly cost |
|---|---|---|
| Control plane | AKS Free tier (no uptime SLA) | $0 |
| Nodes | 2 × Standard_B2s (2 vCPU, 4 GiB), always on, 730 h | about $60–70 |
| Managed disks | 2 × 32 GB Standard SSD (OS) | about $5 |
| Load balancer + public IP | Standard | about $20 |
| Monitoring | Managed Prometheus + Grafana, small | about $10–20 |
| **Total per month** | | **about $95–115** |

## What this tells us

- A small, spiky API costs about 100 times less on Container Apps with scale to zero than on an always-on AKS cluster.
- AKS starts to pay off with many services, steady traffic, or needs that Container Apps cannot meet (custom operators, GPUs, service mesh).
- The biggest saving on AKS would be the cluster autoscaler plus spot nodes for non-critical work.

## Lab 6: LLM Cost Analysis

Model: qwen2.5:3b on Ollama (CPU).

| Environment | Concurrency | Median TTFT (s) | Worst TTFT (s) | Tokens/s | USD per 1M tokens |
|---|---:|---:|---:|---:|---:|
| Laptop | 1 | 0.77 | 4.60 | 4.5 | Not measured |
| Laptop | 4 | 38.01 | 49.88 | 5.0 | Not measured |
| Cloud-size simulation | 1 | 0.40 | 0.66 | 2.8 | 21.06 |
| Cloud-size simulation | 4 | 59.41 | 63.12 | 3.4 | 17.79 |

### Deployment and cost

- Deployment: local Docker, 2 vCPU and 4 GiB memory limit (Option B).
- Assumed cloud price: $0.216/hour.
- Cost formula: hourly price * 1,000,000 / (tokens/s * 3600).
- Container API readiness: 9.358 seconds, excluding model warm-up.
- Higher concurrency improved throughput but increased latency.
- A hosted API charging less than $17.79 per million comparable tokens would be cheaper than this simulated serving cost.
- Scale to zero reduces idle compute costs but introduces cold-start latency.

### Limitations

Cloud costs are estimates, not actual Azure charges.
Laptop electricity costs were not measured.
Limited RAM and CPU affected benchmark performance.
