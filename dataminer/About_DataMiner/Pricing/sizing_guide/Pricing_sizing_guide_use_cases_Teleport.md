---
uid: Pricing_sizing_guide_use_cases_Teleport
description: "Use this Teleports & Earth Stations sizing guide to estimate managed object, connector, storage, and hosting volumes for monitoring teleports and satellite earth stations."
---

# Sizing guide: Teleports & Earth Stations

The cost of monitoring a teleport is primarily driven by the **number of devices and systems** DataMiner monitors, which determines the Managed Objects and, through them, the storage and hosting volumes, and by the **number of device and system types**, which determines the Connector Services. The **availability** of the setup determines the additional hosted nodes and the storage redundancy.

## Parameters

| Parameter | Description |
|-----------|-------------|
| Devices and systems | Individually monitored devices and software systems, e.g. antenna controllers, HPAs, LNBs, up/down converters, modems, spectrum analyzers, switches, servers, and external platforms such as an OSS or ITSM system |
| Device and system types | Distinct models, vendors, or platforms among the devices and systems. Each type requires one connector |
| Availability | Standalone, local high availability, or geographic resilience |
| SaaS | Whether the solution is Skyline-hosted (DaaS) |

## Service volumes

| Category | Service | Units / month | Calculation method |
|----------|---------|:-------------:|---------------------|
| Data Plane | Standard Managed Objects | `devices and systems` | Each device or system is one Standard Managed Object. |
| Data Sources | Connector Services | `device and system types` | One connector per type, regardless of how many devices or systems use it. |
| Automation | Actions | `devices and systems × 20` | Basic control: manual control scripts and scheduled health checks. |
| Storage as a Service | Alarm Updates | `Managed Objects × 300` | ~300 alarm updates per Managed Object per month. |
| Storage as a Service | Information Events | `Managed Objects × 300` | ~300 information events per Managed Object per month. |
| Storage as a Service | Trend Data Points | `Managed Objects × 400,000` | ~400,000 trend data points per Managed Object per month. |
| Storage as a Service | Element Data | `Managed Objects × 100,000` | ~100,000 element data writes per Managed Object per month. |
| DataMiner as a Service | Hosted Managed Objects | `max(Managed Objects × 10,000, 1,000,000)` | Greenfield estimate of 10,000 metrics per Managed Object. The 1M metric DaaS minimum applies. |
| DataMiner as a Service | Hosted Nodes | `0` or `included nodes` | One hosted node is included per 1,000,000 hosted metrics. Local high availability and geographic resilience add one node per included node. Standalone adds none. |

> [!NOTE]
> **Geographic resilience** uses Geo-Redundant Storage (GRS). All Storage as a Service volumes are then charged at 2× the listed rates. The volumes themselves do not change.

## Configured examples

| | Community | S | M | L |
|-|-------:|-------:|-------:|-------:|
| Devices and systems | 25 | 75 | 125 | 300 |
| Device and system types | 5 | 10 | 20 | 28 |
| Availability | Standalone | Standalone | Local HA | Geographic resilience |
| SaaS | Yes | Yes | Yes | Yes |
| **Standard Managed Objects** | 25 | 75 | 125 | 300 |
| **Connector Services** | 5 | 10 | 20 | 28 |
| **Automation Actions** | 500 | 1,500 | 2,500 | 6,000 |
| **Alarm Updates** | 7,500 | 22,500 | 37,500 | 90,000 |
| **Information Events** | 7,500 | 22,500 | 37,500 | 90,000 |
| **Trend Data Points** | 10,000,000 | 30,000,000 | 50,000,000 | 120,000,000 |
| **Element Data** | 2,500,000 | 7,500,000 | 12,500,000 | 30,000,000 |
| **Hosted Managed Objects** | 1,000,000 | 1,000,000 | 1,250,000 | 3,000,000 |
| **Hosted Nodes** (additional) | 0 | 0 | 2 | 3 |
| **Storage redundancy** | ZRS | ZRS | ZRS | GRS (2×) |

For sizing purposes, the following assumptions were used:

- **Earth stations** as a proxy: Community = 1 earth station, S = 3, M = 5, L = 10. An earth station is one large antenna with its RF hardware (antenna control, RF transmit and receive chains, baseband, switching, and spectrum monitoring). A teleport site can have one or more earth stations.
- **~25 devices and systems per earth station**, ~30 for L.
- **Device and system types grow slower than devices and systems**, because the same models and vendors repeat across earth stations: 5, 10, 20, and 28 types.
- **Availability** follows the size of the operation: standalone up to S, local high availability for M, geographic resilience for L.

> [!TIP]
> Actual volumes depend on the number and diversity of the devices and systems, not on the number of antennas. The Community example runs within the [Community Edition](xref:Pricing_Commercial_Models) allowances. [Run your own estimate in the Admin app](https://admin.dataminer.services).

## What does not affect this estimate

- **Number of users**: DataMiner is not seat-licensed. User count has no impact on usage or pricing.
- **Number of antennas or dishes**: Sizing follows the devices and systems DataMiner monitors, not the dish count.
- **Redundant instances of the same type**: A backup HPA or modem adds a Managed Object, but not a connector.
- **Read operations**: Viewing dashboards, spectrum traces, or trend graphs does not generate billable events.

> [!NOTE]
> Automation beyond basic control is charged in addition to this estimate. See the [Automation](xref:Pricing_sizing_guide_services_automation) sizing guide.

> [!IMPORTANT]
> When spectrum is recorded continuously or at a high rate with long retention, validate the storage volumes with a 24-hour sample.
