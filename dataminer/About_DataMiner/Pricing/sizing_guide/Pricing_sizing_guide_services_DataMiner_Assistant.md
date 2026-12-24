---
uid: Pricing_sizing_guide_services_DataMiner_Intelligence
description: "Use this DataMiner Intelligence sizing guide to estimate Model Consumption Units and Intelligence Fabric tool calls, then choose monthly volumes based on your workload."
---

# Sizing guide: DataMiner Intelligence

DataMiner Intelligence is metered with two services: **Model Consumption** for the work done by the language models, and **Intelligence Fabric** for the tool calls that agents make to read data from or act on DataMiner.

For more information, see [DataMiner Intelligence pricing](xref:Pricing_DataMiner_Intelligence).

## Service volumes

| Category | Service | Metering unit | Estimation method |
|----------|---------|:-------------:|---------------------|
| Intelligence | Model Consumption | `Model Consumption Units (MCU)` | Sum of the MCU consumed by all requests to the language models in a month. More capable models consume more MCU for the same request. |
| Intelligence | Intelligence Fabric | `Tool calls`, priced per 1,000 | Number of data and action tool calls in a month, such as querying data or running an Automation script. Supporting calls, such as loading a skill or reading documentation, are not counted. |

## Sizing by workload

| Workload | Profile | MCU / month | Tool calls / month |
|----------|---------|------------:|-------------------:|
| Chat | Small: 1 heavy user at 40 requests per working day | 1.6 | 2,100 |
| Chat | Medium: 5 users at 10 requests per working day | 1.9 | 2,600 |
| Chat | High: 20 users at 10 requests per working day | 7.8 | 10,300 |
| Root cause analysis | Small: up to 10 events per day | 2.1 | 5,700 |
| Root cause analysis | Medium: up to 50 events per day | 10.6 | 28,300 |
| Root cause analysis | High: up to 100 events per day | 21.2 | 56,700 |

> [!TIP]
> These volumes are estimates based on typical usage. Actual consumption depends on the model you choose and the complexity of each request. Observe real consumption during a trial before committing.

## Examples

- 10 users each asking 10 questions per working day (2,200 requests per month) ≈ **3.9** MCU and **5,100** tool calls
- A root cause analysis on 20 events per day (600 events per month) ≈ **4.2** MCU and **11,300** tool calls

## What does not affect this estimate

- **Number of users or agents**: Only the MCU and tool calls count, whether calls come from the built-in agent, user-defined agents, or external agents through MCP.
- **Failed or rejected calls**: Calls that fail, time out, or are rejected are not counted.

## Document Intelligence

[Document Intelligence](xref:docintel) is offered as a fixed monthly package based on the number of pages processed per month: up to 1,000, up to 5,000, or up to 10,000 pages. Count the total number of pages across all documents processed through the Document Intelligence tool. File size and the number of scripts that call it do not matter.
