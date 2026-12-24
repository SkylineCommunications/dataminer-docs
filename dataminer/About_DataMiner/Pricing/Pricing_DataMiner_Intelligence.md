---
uid: Pricing_DataMiner_Intelligence
description: "Learn how DataMiner Intelligence usage is metered, with Model Consumption Units and Intelligence Fabric tool calls, and what the Community Edition includes."
---

# DataMiner Intelligence pricing

This page describes how [DataMiner Intelligence](xref:DataMiner_Intelligence) usage is metered. DataMiner Intelligence does not require a separate license; it is a usage-based service.

## Usage metering

Usage of DataMiner Intelligence is metered using the following metrics:

| Metric | Service | What it measures |
|--------|---------|------------------|
| Model Consumption Units (MCU) | Model Consumption | The work done by the language models. One unit across all models; more capable models consume more MCU. |
| Tool calls | Intelligence Fabric | The data and action tools that agents call to read data from or act on DataMiner, such as querying data or running an Automation script. Supporting calls, such as loading a skill or reading documentation, are not counted. |

[Document Intelligence](xref:docintel) is not metered per page. It is offered as a fixed monthly package based on the number of pages processed.

Like other usage-based services, metering is done at the organization level. Model Consumption and Intelligence Fabric are counted as monthly totals, not pro-rated per day. See [Billing and metering](xref:Pricing_billing_and_metering).

For volume estimates, see [Sizing guide: DataMiner Intelligence](xref:Pricing_sizing_guide_services_DataMiner_Intelligence).

## Usage-based commercial model

Model Consumption and Intelligence Fabric follow the same rules as the other usage-based services. See [Subscription term and discounts](xref:Pricing_billing_and_metering#subscription-term-and-discounts). The [Community Edition](xref:Pricing_Commercial_Models#dataminer-community-edition) includes a monthly allowance for both.
