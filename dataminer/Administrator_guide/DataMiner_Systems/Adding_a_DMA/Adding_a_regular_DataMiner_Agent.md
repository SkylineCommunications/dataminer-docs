---
uid: Adding_a_regular_DataMiner_Agent
description: "Follow these instructions to add a regular DataMiner Agent as a node in a cluster after checking whether all prerequisites are met."
---

# Adding a regular DataMiner Agent as a node in a cluster

## Prerequisites

### General

Verify the prerequisites listed under [Adding a node to a DataMiner cluster](xref:Adding_a_DataMiner_Agent_to_a_DataMiner_System).

> [!IMPORTANT]
> From DataMiner 10.7.2/10.8.0 onwards<!-- RN 47019 -->, all DataMiner Agents already in the cluster must run the same DataMiner version, and the DataMiner Agent you add must run that same version. If this compatibility check fails, the Agent will not be added and SLNet will log the reason.

### Database

- If the DataMiner cluster uses [Dedicated clustered storage](xref:Dedicated_clustered_storage), make sure the new DataMiner Agent (DMA) is configured to use the same clustered storage as the DataMiner cluster you are about to add it to (by modifying the general database settings in its [DB.xml](xref:DB_xml) file to match those of the other DMAs and then restarting the DMA).
- If the cluster uses **STaaS**, additional steps are required. See [Adding a DataMiner Agent to a cluster running STaaS](xref:Adding_a_DMA_to_a_DMS_running_STaaS).

### NATS

- The DataMiner Agent you add must use the same NATS solution as the rest of the cluster. This means that if the cluster has been [migrated to BrokerGateway](xref:BrokerGateway_Migration), the DMA you add also needs to be migrated to BrokerGateway, but if the cluster still uses the SLNet-managed NATS solution, the DMA you add also has to use this solution.
- If a [manual configuration was forced for NATS](xref:Disabling_automatic_NATS_config), you will need to manually adjust your NATS configuration with the added DMA.<!-- RN 42019+42020 -->

### Swarming

- If the cluster uses [Swarming](xref:Swarming), make sure Swarming is enabled on the new DMA before you add it to the cluster.

## Procedure

1. On a DMA that is currently already in the cluster, go to the *System Center* module and select the *Agents* page.

1. In the *Manage* tab, below the list of nodes in the cluster, click *Add*.

1. Enter the IP address of the DMA you want to add and click *Add*.

> [!IMPORTANT]
> Always use the IP address to add a regular DMA to a cluster. Adding Agents based on hostname is only supported for DataMiner Probes.

> [!NOTE]
>
> - Do not use the *Join cluster* button to add a node to an existing cluster. This button should only be used during the [initial setup of a cluster](xref:Setting_up_a_new_DMS_in_DataMiner_Cube).
> - To add a Failover pair to a cluster, first add the primary DMA as a regular node, and then configure Failover. See [Preparing the two DataMiner Agents](xref:Preparing_the_two_DataMiner_Agents).

> [!TIP]
> To verify if your DataMiner cluster is working correctly, you can run the [*SLNet connections between the DataMiner Agents* BPA test](xref:BPA_Check_Cluster_SLNet_Connections). If you are using a DataMiner version prior to 10.6.0/10.6.1 and your system has not been [migrated to BrokerGateway](xref:BrokerGateway_Migration) yet, run the *NATS cluster verification* BPA test.
