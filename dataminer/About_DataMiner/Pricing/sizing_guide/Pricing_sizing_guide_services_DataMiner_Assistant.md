---
uid: Pricing_sizing_guide_services_DataMiner_Intelligence
description: "Estimate Model Consumption Units (MCU) and Intelligence Fabric tool calls for DataMiner Intelligence, including the Community Edition allowance."
---

# Sizing guide: DataMiner Intelligence

DataMiner Intelligence usage is metered with two services: **Model Consumption**, for the work done by the language models, and **Intelligence Fabric**, for the tool calls that agents make to read data from or act on DataMiner. There is no per-user, per-seat, or per-analysis fee.

For how DataMiner Intelligence is metered, see [DataMiner Intelligence pricing](xref:Pricing_DataMiner_Intelligence).

## Service volumes

| Category | Service | Metering unit | Estimation method |
|----------|---------|:-------------:|---------------------|
| Intelligence | Model Consumption | `Model Consumption Units (MCU)` | Sum of the MCU consumed by all model requests in the organization in a month. MCU combines input, cached input, and output across all models into one comparable unit. More capable models consume MCU faster for the same request. |
| Intelligence | Intelligence Fabric | `Billable tool calls`, priced per 1,000 | Count of the billable tool calls in the organization in a month (see [Which tool calls count](#which-tool-calls-count)). |

Both services are **monthly counters**: usage is summed per organization per calendar month, not pro-rated per day.

### Which tool calls count

Only data and action tools are billable:

- Data tools, such as querying data or creating a CSV from a query.
- Action tools, such as running an Automation script.
- User-defined data and action tools (GQI, user-definable APIs, Automation).
- Data and action tools exposed through MCP to external agents.

Calls from the built-in agent, user-defined agents, and external agents through MCP all count the same.

Not counted:

- Supporting tools: loading skills, searching documentation, discovering schemas and data sources, reading script metadata, code execution in the sandbox, file handling, and agent internals such as planning and memory.
- Calls that fail, are canceled, interrupted, or time out, or that are denied when an approval is rejected.
- Retries of the same call: a call is counted once.
- New tools that are not yet classified.

## Community Edition

Every organization gets **1 MCU** and **2,000 billable tool calls** per month as part of the Community Edition. The allowance is shared across all users and workloads in the organization and is deducted once, before any subscription or pay-per-use. Users can choose any supported model; more capable models use up the MCU allowance faster.

At the sample ratios below, the allowance covers roughly 100 complex root cause analyses per month.

## Sizing by workload

The profiles below are planning aids based on observed sample usage. Actual consumption depends on the model you choose and the complexity of each request.

| Profile | Workload | Monthly requests or events | MCU / month | Billable tool calls / month |
|---------|----------|---------------------------:|------------:|----------------------------:|
| Chat – Small | 1 heavy user at 40 requests per working day, or 5 users at 8 | 880 | 1.6 | 2,100 |
| Chat – Medium | 5 users at 10 requests per working day | 1,100 | 1.9 | 2,600 |
| Chat – High | 20 users at 10 requests per working day | 4,400 | 7.8 | 10,300 |
| Complex RCA – Small | 1–10 events per day, sized at 10 | 300 | 2.1 | 5,700 |
| Complex RCA – Medium | 11–50 events per day, sized at 50 | 1,500 | 10.6 | 28,300 |
| Complex RCA – High | 51–100 events per day, sized at 100 | 3,000 | 21.2 | 56,700 |

The volumes above are totals before the Community Edition allowance is deducted. Chat profiles assume 22 working days per month; root cause analysis (RCA) profiles assume 30 days per month.

To size your own workload, use these sample ratios:

| Workload | MCU per request or event | Billable tool calls per request or event |
|----------|-------------------------:|-----------------------------------------:|
| Chat and standard insights | about 0.0018 | about 2.3 |
| Complex root cause analysis | about 0.007 | about 19 (out of about 40 total tool calls) |

When you combine workloads, add up their volumes and deduct the Community Edition allowance once.

## Examples

- 10 users each asking 10 questions per working day: 10 × 10 × 22 = 2,200 requests ≈ **3.9 MCU** and **5,100** billable tool calls per month.
- An agent that runs a root cause analysis on 20 events per day: 20 × 30 = 600 events ≈ **4.2 MCU** and **11,300** billable tool calls per month.

## What does not affect this estimate

- **Number of users or agents**: Only the MCU consumed and the billable tool calls count.
- **Supporting tool calls**: Loading skills, reading documentation, or discovering data sources are not billed.
- **Failed or rejected calls**: Only completed calls count.

## Document Intelligence

[Document Intelligence](xref:docintel) is not metered per page. It is offered as a fixed monthly package based on the number of pages you process per month: up to 1,000, up to 5,000, or up to 10,000 pages. To choose a package, count the total number of pages across all documents processed through the Document Intelligence tool in a month (PDF, Word, Excel, images). File size and the number of scripts that call Document Intelligence do not matter.
