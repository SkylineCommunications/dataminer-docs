---
uid: About_DMA_Failover
description: "Discover how DMA Failover works by teaming a DataMiner Agent with a backup DMA that takes over automatically or manually when needed."
---

# About DMA Failover

Each DataMiner Agent in a DataMiner system can be teamed up with a dedicated backup DMA. Within a DMA Failover team, the backup DMA will continuously be synchronized so that, at all times, it is ready to take over from its team member the moment that one fails.

![Failover](~/dataminer/images/Failover.png)<br>
*The Failover Config window in DataMiner 10.6.5*

> [!NOTE]
> This feature is not available if [Swarming](xref:Swarming) is enabled.

> [!IMPORTANT]
> Failover has reached [End of Engineering](xref:Software_support_life_cycles) and is being replaced by [Swarming](xref:Swarming). For new systems, we recommend using Swarming in combination with [Node Recovery](xref:NodeRecovery_About) instead. See [Redundancy](xref:Overview_Architecture_and_components#redundancy).

## Virtual DMA teams

When you team up a particular DataMiner Agent with a backup DMA, a virtual DMA team will be created. Two new IP addresses will be assigned to this virtual DMA team, which will be used as the virtual IP addresses of the online DMA in the Failover pair. Alternatively, from DataMiner 10.2.0/10.1.8 onwards, a hostname can be assigned to the virtual DMA team instead.

However, note that if a DMS already contains a DMA that was added based on its hostname or a Failover pair based on hostname, any Failover pairs you add to that DMS have to be configured based on hostname. Similarly, if a DMS already contains a Failover pair with virtual IP addresses, other Failover pairs in that same DMS also have to be configured with virtual IP addresses. This way you avoid mixing two different environments in one DMS. From DataMiner 10.2.0 [CU21]/10.3.0 [CU9]/10.3.12 onwards, such a mix of environments is not allowed.<!--RN 37075-->

> [!NOTE]
> Any given DMA can only be part of one virtual DMA team. In other words, one DMA cannot act as a backup for more than one DMA.

## Team roles and synchronization

Within a DMA team, the two team members will act as peers. In other words, they will not act as primary DMA versus secondary DMA, but as active/online DMA versus passive/backup DMA.

By default, all synchronization traffic between the active and the passive team member will pass via the corporate network. If necessary, both team members can also be equipped with an additional network card.

## Manual and automatic Failover

The decision when to switch from the active to the passive DMA can be taken either by a person (i.e., manual Failover) or by the DMAs themselves (i.e., automatic Failover). In the latter case, the two DMAs in the team will check each other’s status by exchanging heartbeats.
