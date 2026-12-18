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
| Model Consumption Units (MCU) | Model Consumption | The work done by the language models. MCU combines input, cached input, and output across all models into one comparable unit. More capable models consume MCU faster. |
| Billable tool calls | Intelligence Fabric | The data and action tools that agents call to read data from or act on DataMiner, such as querying data or running an Automation script. Supporting calls, such as loading a skill or reading documentation, and failed calls are not counted. |

[Document Intelligence](xref:docintel) is not metered per page. It is offered as a fixed monthly package based on the number of pages processed.

Like other usage-based services, metering is done at the organization level. Model Consumption and Intelligence Fabric are counted as monthly totals, not pro-rated per day. See [Billing and metering](xref:Pricing_billing_and_metering).

For volume estimates, see [Sizing guide: DataMiner Intelligence](xref:Pricing_sizing_guide_services_DataMiner_Intelligence).

## Usage-based commercial model

There is no per-user fee. Both services follow the same rules as the other usage-based services: graduated pay-per-use, or a subscription of 1 to 36 months with volume discounts for 12 months or more. See [Subscription term and discounts](xref:Pricing_billing_and_metering#subscription-term-and-discounts).

Every organization gets 1 MCU and 2,000 billable tool calls per month as part of the Community Edition. Usage above the Community Edition allowance and any subscription is charged at the pay-per-use rate. Usage is not throttled.
