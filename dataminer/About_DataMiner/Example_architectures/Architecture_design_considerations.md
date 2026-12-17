---
uid: Architecture_design_considerations
description: "Review network, platform, virtualization, storage, backup, and sizing guidelines that apply when you design a DataMiner System architecture."
keywords: architecture, design, latency, network, virtualization, backup, disaster recovery, sizing, pitfalls
---

# Architecture design considerations

The guidelines on this page apply to all [DataMiner System architectures](xref:Overview_Architecture_and_components). Taking them into account early in the design helps you avoid issues that are difficult to fix once the system is in production.

## Network

- **Latency between DataMiner nodes**: A latency between 30 ms and 50 ms or lower is recommended, along with a throughput between 100 Mbps and 1 Gbps. Higher latency does not prevent cluster synchronization, but it can become an issue when many values need to be exchanged between nodes. See [Network Requirements](xref:DataMiner_Compute_Requirements#network).

- **Latency within self-managed database clusters**: OpenSearch nodes must not be spread over high-latency links. For geo-redundant setups, see [Geo-redundant system](xref:Architecture_geo_redundant#network-requirements).

- **Reachability**: Every DataMiner node must be able to reach every other node in the cluster and all storage nodes it uses. With STaaS, every node needs outbound HTTPS access, directly or via a proxy. See [Setting up STaaS](xref:Setting_up_StaaS).

- **Ports and firewalls**: The required ports between DataMiner nodes, clients, and storage nodes must be opened. See [Configuring the IP network ports](xref:Configuring_the_IP_network_ports).

- **Name resolution and time**: Hostnames must resolve correctly on all nodes, and all servers must use the [same time source](xref:General_configuration#how-do-i-synchronize-time-settings-within-a-dms). Recovery procedures often depend on DNS and hostnames.

- **Unreliable WAN links**: Do not make critical functions depend on unreliable links. Compatible [Edge Nodes](xref:About_Edge_Nodes) can collect and buffer data locally. If a site must be able to operate completely independently, consider deploying a separate DMS instead. Simply placing a local DMA from the central cluster on site does not remove its dependency on central storage.

## Platforms and virtualization

- **Operating systems**: DataMiner nodes run on Windows Server. Self-managed Cassandra and OpenSearch nodes run on Linux. Cassandra is no longer supported on Windows from Cassandra 4.x onwards.

- **Virtualization**: Running DataMiner and the database nodes on virtual machines is common and fully supported. Make sure the virtual machines get the CPU, memory, and disk performance described in the [compute requirements](xref:DataMiner_Compute_Requirements), and avoid overcommitting resources on the hypervisor.

  Note that **high availability of the hypervisor is not the same as application redundancy**. Restarting a virtual machine on another host protects against hardware failure, but not against issues in the operating system, DataMiner, or the database. It also causes downtime during the restart.

- **Separate failure domains**: Place redundant DataMiner nodes and database nodes on different physical hosts, storage systems, and if possible power feeds. Two "redundant" virtual machines on the same host are not redundant.

- **Disk performance**: DataMiner and especially the database nodes require fast storage with low latency. Shared storage arrays used by many virtual machines can become a bottleneck.

## Storage

- **The storage is part of the critical path.** DataMiner cannot start if its storage is not available. When you design redundancy for DataMiner nodes, also design redundancy for the storage.

- **Design database redundancy for the selected platform.** If you intend to use self-managed storage, keep in mind that production OpenSearch clusters need at least three cluster-manager-eligible nodes and an odd number of voting nodes. Cassandra capacity and availability depend on replication and consistency settings, not the same voting model. For a hardware-redundant starting point, see [Dedicated clustered storage](xref:Dedicated_clustered_storage).

- **Plan for growth**: Trending, alarms, and solutions such as EPM or MediaOps can generate large amounts of data. With self-managed storage, monitor disk usage and plan capacity ahead. STaaS scales automatically.

- **Deprecated storage setups**: Setups with a separate database per DMA are deprecated. If your system still uses such a setup, plan a migration to [STaaS](xref:STaaS) or [dedicated clustered storage](xref:Dedicated_clustered_storage).

## Backups and disaster recovery

- **DataMiner backups**: Skyline manages DaaS backups under the [DaaS backup policy](xref:Creating_a_DaaS_system_FAQ#what-backup-policy-does-a-daas-system-have). For a self-managed DMS, configure automatic [DataMiner backups](xref:Backing_up_a_DataMiner_Agent_in_DataMiner_Cube) and store them outside the compute hosts.

- **Storage backups**: With STaaS, daily backups are taken automatically and retained for 30 days. With self-managed storage, configure backups of Cassandra and OpenSearch with their native snapshot mechanisms, and schedule them close to the DataMiner backups so the restore points match as closely as possible.

- **Virtual machine snapshots** are not a replacement for database backups, as they do not guarantee a consistent state of a distributed database.

- **Test your recovery**: Regularly test restoring a node and, for critical systems, the full system. Document the recovery procedure, including the dependencies on DNS, certificates, licenses, and network configuration.

- **Define your targets**: Decide how long the system may be unavailable and how much data may be lost, and choose the redundancy and backup strategy accordingly.

## Sizing

- Size every DataMiner node and every self-managed database node according to the [DataMiner Compute Requirements](xref:DataMiner_Compute_Requirements). The number of elements is only one factor. Polling frequency, the number of parameters and table rows, trending, alarm rates, and the solutions you use also have a large impact.

- **Keep spare capacity.** With [Swarming](xref:Swarming), the remaining nodes must be able to take over supported workloads from a failed node, so no node should run at full capacity.

- Separate roles when the load grows, for example nodes for user-facing functionality and nodes for polling, so that heavy polling does not affect the user experience.

## Operations

- **Responsibilities**: Clearly define who is responsible for each part of the system: the DataMiner configuration, the servers and virtual machines, the operating systems, the databases, the network, and the backups.

- **Monitoring the monitoring system**: [Connect to dataminer.services](xref:Connecting_your_DataMiner_System_to_the_cloud) for [proactive support](xref:Proactive_Support) and [CDMR health monitoring](xref:CDMR), alongside monitoring of self-managed compute and databases.

- **Upgrades**: Skyline manages DaaS maintenance under the [planned maintenance policy](xref:DaaS_Planned_Maintenance_Policy). For a self-managed DMS, validate upgrades in [staging](#lab-and-staging-environments) and prepare recovery procedures. Using the same DataMiner version on all nodes in a DMS is highly recommended (see [Upgrading a DataMiner Agent](xref:Upgrading_a_DataMiner_Agent)).

## Lab and staging environments

Lab and staging environments are not separate architectures. They are additional DataMiner Systems, usually smaller, that you use alongside production:

- A **lab** or development system is used to build and try out connectors, scripts, dashboards, and other solution items.

- A **staging** system is used to validate changes and DataMiner upgrades before they go to production.

- A **proof-of-concept** system is used to evaluate DataMiner for a specific use case. A [one-box system](xref:Architecture_single_agent), for example on DaaS, is often sufficient.

The closer staging is to production, the more issues it catches. Use the same storage architecture, the same redundancy model, the same DataMiner version, and representative data and connectors.

### Promoting changes to production

As a best practice, manage your solution as code and roll out changes as versioned packages:

1. Build and store your connectors, scripts, and other items in source control.

1. Create versioned [application packages](xref:ApplicationPackages), ideally with a [CI/CD pipeline](xref:CICD).

   See [Creating a multi-artifact DataMiner package](xref:CICD_Tutorial_For_Other_Items_Multi-Artifact_DataMiner_Package_VisualStudio_And_GitHub).

1. Deploy the package to staging via the [Catalog](xref:About_the_Catalog_app) and validate it.

1. Deploy the same tested package version to production.

This gives you a clear history of what was deployed where, and makes it easy to roll back to an earlier version.

Alternatively, you can use the export and import functionality of DataMiner, for example by [exporting and importing packages](xref:Exporting_and_importing_packages_on_a_DMA) or [exporting elements and services to a .dmimport file](xref:Exporting_elements_services_etc_to_a_dmimport_file) and [importing them](xref:Importing_elements_services_etc_from_a_dmimport_file). This works without source control, but you lose the benefits of managing deployments as code and of clean package versioning.

## Common pitfalls

| Pitfall | Why it is a problem |
|--|--|
| Redundant DataMiner nodes with a single database node | The database is a single point of failure, so the system is not redundant. |
| Two-node OpenSearch clusters | No voting majority is possible when one node fails. |
| Stretching a database cluster over a high-latency link | The database cluster can become unstable or unavailable. |
| Relying only on hypervisor high availability or virtual machine snapshots | These do not protect against application or database issues and do not guarantee consistent database backups. |
| All redundant nodes on the same physical host or storage array | One hardware failure takes down all redundant nodes. |
| A staging system with a different storage architecture than production | Issues that only occur in production are not detected during testing. |
| No spare capacity in the cluster | When a node fails, the remaining nodes cannot take over its load. |
| Keeping a small, non-redundant system after it has become business-critical | The architecture no longer matches the importance of the system. Review the architecture when the role of the system changes. |
