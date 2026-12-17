---
uid: DataMiner_Compute_Requirements
keywords: system requirements, .NET requirements, dotnet requirements
description: For optimal performance, make sure DataMiner has sufficient RAM, vCPUs, etc. Unless STaaS is used, minimum requirements for data storage also apply.
---

# DataMiner Compute Requirements

> [!IMPORTANT]
> If you use [DataMiner as a Service (DaaS)](xref:Creating_a_DMS_in_the_cloud), your entire DataMiner setup is automatically configured for optimal performance.

To make sure your DataMiner System performs optimally, it is important that sufficient resources are available. The overview below shows the requirements for a DataMiner setup using the latest version of DataMiner, with self-managed Cassandra and OpenSearch databases. However, we **recommend using [Storage as a Service](xref:STaaS) instead**. If you use STaaS, only the requirements for DataMiner itself will be relevant for you.

Minimum requirements are displayed in gray, default requirements in light blue, and requirements for high-end applications in dark blue. Below this, you will find more detailed information on the requirements.

> [!TIP]
> For all information on client requirements, see [DataMiner Client Requirements](xref:DataMiner_Client_Requirements).

> [!NOTE]
> A small-scale system with up to 100 average elements can run DataMiner, Cassandra, and OpenSearch on one server, including in production when the workload fits the applicable requirements and its availability needs permit a single compute and storage failure domain (see [One-box system](xref:Architecture_single_agent)). See the reduced [Single-server deployments](#single-server-deployments) profiles. Above 100 elements, do not run all three components on one server. For any profile, Cassandra and OpenSearch can run in one Linux environment or in separate Linux environments; if they share an environment, allocate the cumulative resources for both databases.

## DataMiner requirements

To make sure you have immediate access to all the data from your system and to ensure that actions you want to perform are done instantly, sufficient hardware resources must be available and the correct software must be used.

![DataMiner setup](~/dataminer/images/dataminer-compute-requirements_V04_Outline.svg "DataMiner setup")

### RAM

A DataMiner System can need a lot of RAM depending on the size of your network. There is a significant difference between “regular” DataMiner Systems and systems where a lot of aggregation is needed.

As a rule, between 16 GB and 128 GB RAM is needed, although 128 GB is an exceptionally high value that mostly applies for EPM/CPE environments.

> [!NOTE]
> The data rate and latency are also important in the choice of RAM (e.g., DDR4-3200 with ECC).

### Disk

DataMiner itself, without taking the database for persistent storage into account, does not require a disk with huge capacity. However, we do recommend using an SSD as we regularly write to files. We recommend a 128 GB SSD, ideally a hot-swappable RAID1 pair.

In addition, the disk throughput is of vital importance. The following minimum requirements apply:

- 4 KiB blocks should be 10 MB/s or higher.

- 512 KiB blocks should be 300 MB/s or higher.

- The average latency should be lower than 10 ms.

### CPU

DataMiner is very demanding in concurrency, as a lot of actions usually happen in parallel. Though typically the performed actions are not lengthy or bulky, heavy actions can occur in EPM/CPE environments where a lot of aggregation is needed.

A minimum of 4 vCPUs is required (typically for up to 100 average elements). 8 vCPUs is recommended (typically for up to 250 average elements). In very demanding environments, such as EPM/CPE environments, 16 vCPUs is preferable.

### Network

The network speed and latency are also an important factor in DataMiner performance. Pure inter-DataMiner communication mostly uses smaller messages, so a small latency is important. For read and write actions to the storage nodes, a decent throughput is recommended. The common gigabit networks will not be overloaded by a DataMiner System. We understand that keeping the latency low is not always possible towards remote sites. As such, having a higher latency is not problematic for synchronization of your cluster, but it could become an issue if a high number of values need to be transferred between remote nodes. Check with Skyline if this is the case for you.

As a rule, we recommend a throughput ranging from 100 Mbps to 1 Gbps and a latency ranging from < 50 ms to < 30 ms.

In addition, each DataMiner Agent and database node should be given a **static IP address** within the network. Dynamically assigning an IP address to the DMA at startup could cause functionality and configurations to break. Assigning a static IP address to the machines hosting the DMAs and DB nodes ensures that they will be able to reliably reach each other within the network.

### Operating System

For all supported DataMiner versions, we support all Windows versions that Microsoft currently supports. <!-- However, we recommend that you use the latest Windows Server version. This will not only allow you to make use of the latest features, but also ensures that you will get support and security patches for as long as possible.  -->At the moment, Windows Server 2025 is the recommended version.

IIS (Internet Information Services) is a required component, as DataMiner uses it to host its webpages.

### Time

If there is more than one DataMiner Agent in your cluster, the time in the cluster must be synchronized (NTP). In addition, all DataMiner Agents in the cluster must be configured to use the same time zone.

### Microsoft .NET

In the table below, you can find which .NET (Framework) versions are required for specific DataMiner versions.

| DataMiner version       | Required .NET (Framework) versions        |
|-------------------------|-------------------------------------------|
| DataMiner Feature Release 10.6.11 and higher<br>DataMiner Main Release 10.6.0 [CU8] and higher<br>DataMiner Main Release 10.5.0 [CU20] and higher | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631) and .NET 10.0 (download the latest Hosting Bundle under ASP.NET Core Runtime from [dotnet.microsoft.com](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)) |
| DataMiner Feature Release 10.6.1 and higher<br>DataMiner Main Release 10.6.0 and higher<br>DataMiner Main Release 10.5.0 [CU10] and higher<br><!--RN 44121--> | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631), .NET 8.0 (download the latest Hosting Bundle under ASP.NET Core Runtime from [dotnet.microsoft.com](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)), and NET 10.0 (download the latest Hosting Bundle under ASP.NET Core Runtime from [dotnet.microsoft.com](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)) |
| DataMiner Feature Release 10.4.10 to 10.5.12<br>DataMiner Main Release 10.5.0 to 10.5.0 [CU9]<br>DataMiner Main Release 10.4.0 [CU7] and higher<br>DataMiner Main Release 10.3.0 [CU19] and higher<!--RN 38015, RN 38710, RN 40498--> | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631) and .NET 8.0 (download the latest Hosting Bundle under ASP.NET Core Runtime from [dotnet.microsoft.com](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)) |
| DataMiner Feature Release 10.4.3 to 10.4.9<!--RN 37969--><br>DataMiner Main Release 10.4.0 to 10.4.0 [CU6]<br>DataMiner Main Release 10.3.0 [CU12] to 10.3.0 [CU18] | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631), [.NET 6.0](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-6.0.36-windows-hosting-bundle-installer) and .NET 8.0 (download the latest Hosting Bundle under ASP.NET Core Runtime from [dotnet.microsoft.com](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)) |
| DataMiner Feature Release 10.3.9 to 10.4.2 | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631) and [.NET 6.0](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-6.0.36-windows-hosting-bundle-installer) |
| DataMiner Feature Release 10.3.3 to 10.3.8<br>DataMiner Main Release 10.3.0 [CU3] to 10.3.0 [CU11] | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631), [.NET 5.0](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-5.0.17-windows-hosting-bundle-installer), and [.NET 6.0](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-6.0.36-windows-hosting-bundle-installer) |
| DataMiner Feature Release 10.1.12 to 10.3.2<br>DataMiner Main Release 10.3.0 [CU2] | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631) and [.NET 5.0](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-5.0.17-windows-hosting-bundle-installer) |
| DataMiner 10.1.11 | [Microsoft .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631) |
| DataMiner versions prior to 10.1.11 | Microsoft .NET Framework 4.6.2 |

> [!NOTE]
>
> - If you install DataMiner using the [v5.0 Installer](xref:Installing_DM_using_the_DM_installer), the required .NET (Framework) versions will be **included in the installation**, so there is no need to install these separately.
> - We recommend always upgrading to the latest .NET Framework version.
> - Multiple .NET versions can run on the same machine without any problem. You can for example have .NET 7, .NET 8, and .NET 9 installed at the same time. In fact, major .NET versions are not cross-compatible, which means that if .NET 8.0 is required, it is not sufficient to only have .NET 9.0 installed, but you will need to install .NET 8.0 as well.

<div style="display: flex; align-items: center; justify-content: space-between; margin: 0 auto; max-width: 100%;">
  <div style="border: 1px solid #ccc; border-radius: 10px; padding: 10px; flex-grow: 1; background-color: #DEF7FF; margin-right: 20px; color: #000000;">
    <b>💡 TIPS TO TAKE FLIGHT</b><br>Are you not sure which versions you have installed? Take a look at <a href="https://learn.microsoft.com/en-us/dotnet/framework/migration-guide/how-to-determine-which-versions-are-installed" style="color: #657AB7;">Microsoft's guide</a> on this topic. You can also consult their <a href="https://learn.microsoft.com/en-us/dotnet/framework/install/" style="color: #657AB7;">.NET Framework installation guide</a>.
  </div>
  <img src="~/images/Skye.svg" alt="Skye" style="width: 100px; flex-shrink: 0;">
</div>

### Microsoft Visual C++

- From DataMiner versions 10.3.9, 10.3.0 [CU6], and 10.2.0 [CU18] onwards<!-- RN 36745 -->, only Microsoft Visual C++ **2015** or newer is required. In earlier DataMiner versions, both Microsoft Visual C++ **2010** and Microsoft Visual C++ **2015** or newer are required.

- From DataMiner 10.5.0 [CU11]/10.6.0 [CU1]/10.6.3 onwards, **version 14.44.35211.0** or higher of the **Microsoft Visual C++ x86/x64 redistributables** must be installed. For 10.5.x feature release versions starting from DataMiner **10.5.2**, **version 14.40.33816** or higher of the Microsoft Visual C++ x86/x64 redistributables must be installed. The latest version of the redistributables can be downloaded from the [Microsoft website](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version):

  - [vc_redist.x86.exe](https://aka.ms/vs/17/release/vc_redist.x86.exe)
  - [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)

> [!NOTE]
>
> - If you want to **uninstall** Microsoft Visual C++ 2010, make sure to do so only **after upgrading** to 10.3.9, 10.3.0 [CU6], or 10.2.0 [CU18], as otherwise the upgrade will fail.
> - Microsoft Visual C++ versions 2015 up to 2022 are backwards-compatible, and only one version can be installed at the same time. For this reason, we recommend updating to the latest version of Microsoft Visual C++ 2022.

### Computer name

DataMiner requires a server with a name that is **no longer than 15 characters**. Make sure the name does not contain any characters that are disallowed in NetBIOS computer names or DNS host names. For more information, refer to [learn.microsoft.com](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/naming-conventions-for-computer-domain-site-ou#netbios-computer-names).

## Standalone Cloud Gateway server requirements

If you want to [connect your system to dataminer.services](xref:Connecting_your_DataMiner_System_to_the_cloud) but would prefer to use a dedicated Cloud Gateway server for this, the server will need to meet the following requirements:

### Operating System

See "Operating system" under [DataMiner requirements](#dataminer-requirements).

### RAM

A minimum of 4 GB will be required to smoothly run the necessary services on the server.

### CPU

The processes are not CPU-heavy and do not require a lot of parallel computing. This means that 4 vCPUs should be enough.

### Network

See "Network" under [DataMiner requirements](#dataminer-requirements).

## Single-server deployments

The requirements on this page are meant for DataMiner Agents and database nodes that run on dedicated servers, with Cassandra and OpenSearch as multi-node clusters. Simply adding up their full-size requirements (for example 16 vCPUs and 32 GB RAM for *each* database) greatly oversizes a small system. If DataMiner, Cassandra, and OpenSearch run together on one physical server, use one of the reduced profiles below for workloads up to 100 average elements.

> [!IMPORTANT]
> The Micro, Small, and Compact profiles can be used for small-scale production when their workload assumptions fit and the required availability permits a single server. A single server is a single point of failure, Cassandra and OpenSearch run as single nodes, and you need to arrange database backups yourself. Above 100 elements or when high availability is required, use a different topology, such as a [centralized cluster](xref:Architecture_centralized_cluster), instead of running all three components on one server.

The profiles apply under these conditions:

- The data sources are located on the same LAN as the server.
- The connectors are of average complexity (no EPM/CPE environments, no heavy aggregation, and no high-rate streaming). For heavier workloads, use a topology with separate compute and database servers.
- Polling, trending, and data retention are moderate. If any of these is above average, choose a topology sized for that load rather than extending a single-server profile.

The vCPU and RAM totals below include DataMiner and both databases. The component allocations in parentheses can be provisioned separately or summed when the databases share a Linux environment.

| Profile | Elements | Layout | vCPUs | RAM | Disk (SSD) |
|--|--|--|--|--|--|
| Micro | Up to 15 | DataMiner on Windows; Cassandra and OpenSearch together in one Linux environment (WSL) | 8 | 16 GB | Approximately 450 GB |
| Small | 16 to 49 | DataMiner on a Windows VM; databases in one Linux VM or separate Linux VMs | 14 (6 + 4 + 4) | 32 GB (16 + 8 + 8) | Approximately 480 GB |
| Compact | 50 to 100 | DataMiner on a Windows VM; databases in one Linux VM or separate Linux VMs | 24 (8 + 8 + 8) | 64 GB (32 + 16 + 16) | Approximately 500 GB |

Above 100 elements, do not run DataMiner, Cassandra, and OpenSearch together on a single server. Choose a suitable architecture, for example [DataMiner with STaaS](xref:STaaS) or [dedicated clustered storage](xref:Dedicated_clustered_storage). If you used WSL, [decommission it](xref:Decommissioning_WSL) as part of the migration.

Keep the following in mind:

- **Database placement and resources**: For any profile, Cassandra and OpenSearch can run in the same Linux environment or in separate Linux environments. When they share an environment, allocate the sum of their individual CPU and RAM requirements. Below 50 elements, the Small profile allocates 4 vCPUs and 8 GB RAM to each database; together they need 8 vCPUs and 16 GB RAM. DataMiner itself keeps its minimum of 16 GB RAM, except in the Micro profile, where 16 GB is shared with the databases and only suitable for monitoring and control.

- **WSL**: Running the databases in WSL, for example with the [pre-installed DataMiner Virtual Hard Disk](xref:Using_a_pre_installed_DataMiner_Virtual_Hard_Disk), has the smallest footprint, but if the server has sufficient resources, use separate virtual machines. If you use WSL, limit its memory and processors in the *.wslconfig* file so that it cannot starve DataMiner.

- **Heap sizes**: Configure the Cassandra and OpenSearch heap sizes manually. As a rule, Cassandra needs a heap of about 2 GB on a machine with 8 GB RAM, and OpenSearch needs about 50% of the RAM of its machine. The automatic OpenSearch heap configuration assumes that OpenSearch is the only application on the machine, so it would take too much memory from DataMiner and Cassandra.

- **Disk**: Use SSD disks, and make sure the disk throughput requirements mentioned on this page are met. As there is no database replication to fall back on, mirror the disks (e.g., RAID 1).

- **Element count**: The number of elements is only an indication. The actual requirements also depend on the number of parameters, the complexity of the connectors, the polling frequency, the trending configuration, the alarm volume, and the retention.

- **Hypervisor overhead**: If you split the profile over multiple virtual machines, add resources for the hypervisor (e.g., at least 2 logical processors and 8 GB RAM on top of the sum of the VMs).

## Self-hosted storage

![self-hosted storage](~/dataminer/images/Self-hosted_Storage.svg)

### Cassandra requirements

For DataMiner Agents that make use of one or more Cassandra nodes for their [system database](xref:About_storage), additional requirements apply. For these, we follow Cassandra’s official [guidelines](https://docs.datastax.com/en/dseplanning/docs/capacityPlanning.html).

Cassandra nodes must be hosted on Linux. For small-scale setups, Cassandra can be hosted on the same server as DataMiner using WSL (Windows Subsystem for Linux). To set this up, you can use the [pre-installed DataMiner Virtual Hard Disk](xref:Using_a_pre_installed_DataMiner_Virtual_Hard_Disk).

> [!IMPORTANT]
> Using a self-managed data storage architecture is not recommended. Instead, we recommend using [Storage as a Service (STaaS)](xref:STaaS), so that you will not need to maintain any Cassandra nodes.

#### Cassandra software

For all supported DataMiner versions, we support all Cassandra versions that Apache Cassandra currently supports. At the moment, Cassandra **5.0** is the recommended version.

> [!IMPORTANT]
>
> - Cassandra 3.11 reached end of life (EOL) in September 2024, when Apache Cassandra 5.0 was released. It no longer receives security patches, bug fixes, or community support on any operating system. If you are still running Cassandra 3.11, we **strongly recommend upgrading to Cassandra 5.0** as soon as possible.
> - Windows is no longer supported from Cassandra 4.0 onwards. If you are upgrading from Cassandra 3.11 on Windows, you will also need to **migrate your Cassandra database to a Linux server** as part of the upgrade process.

#### RAM

While the amount of required RAM depends on the amount of hot data, the following conventions apply:

- ECC RAM should always be used, as Cassandra has few internal safeguards to protect bit-level corruption.

- The Cassandra heap requires 8 GB of memory, but on systems with a heavy load more may be necessary.

- As a rule, 32 GB RAM is enough, with maximum 8 GB assigned to the JVM.

> [!NOTE]
> For small systems that run on a single server, the reduced profiles apply. See [Single-server deployments](#single-server-deployments).

#### Disk

Ideally, a Cassandra server should have 2 disks. This is mandatory if you use HDD, and optional if you use SSD. This is because Cassandra has 2 write cycles, one for the commit log (which will be accessed for every write from the client application), and one for the sstables (the real storage of the data). As such, read and write speed will benefit from an SSD. There is no need to opt for RAID1, as replication should be handled by the cluster configuration.

In addition, the disk throughput is of vital importance. The following minimum requirements apply:

- 4 KiB blocks should be 10 MB/s or higher.

- 512 KiB blocks should be 300 MB/s or higher.

- The average latency should be lower than 10 ms.

#### CPU

Like DataMiner, Cassandra requires high concurrency. It also needs significant CPU power for actions like compaction and repair, and the write speed is bound to the performance of the CPU.

We recommend 16 vCPUs.

#### Network

A high-speed network is required to be able to transfer the data between the different nodes. The higher the replication factor, the more data needs to be transferred in the Cassandra cluster. Though there is no real minimum specification for network latency in a Cassandra cluster, it should be as low as possible.

#### Operating System

We recommend installing Cassandra on Linux. In fact, from Cassandra 4.0 and DataMiner 10.4.x onwards, only Linux is supported.

For information on compatibility between specific Cassandra versions and operating system versions or builds, refer to the official Cassandra documentation.

#### Time

If there is more than one Cassandra node, the time in the cluster must be synchronized (NTP).

### OpenSearch requirements

Several DataMiner features are only available if your data storage setup includes an [indexing database](xref:Indexing_Database). For any new DataMiner installations, this should be OpenSearch.

While for past DataMiner versions Elasticsearch could be used as an alternative, this is no longer supported as of DataMiner 10.7.x.

> [!IMPORTANT]
> Using a self-managed data storage architecture is not recommended. Instead, we recommend using [Storage as a Service (STaaS)](xref:STaaS), so that you will not need to maintain any OpenSearch nodes.

#### OpenSearch software

For all supported DataMiner versions, we support all OpenSearch versions currently supported by the OpenSearch Software Foundation. At the moment, OpenSearch **3.x** is the recommended version.

#### RAM

At least 32 GB RAM is required; 64 GB is recommended. Going for 128 GB would be excessive, as heap sizing and swapping could become a problem.

> [!NOTE]
> For small systems that run on a single server, the reduced profiles apply. See [Single-server deployments](#single-server-deployments).

#### Disk

An SSD is recommended. If you do opt for HDD, 15K RPM is advised. There is no need to opt for RAID1, as replication should be handled by the cluster configuration.

In addition, the disk throughput is of vital importance. The following minimum requirements apply:

- 4 KiB blocks should be 10 MB/s or higher.

- 512 KiB blocks should be 300 MB/s or higher.

- The average latency should be lower than 10 ms.

#### CPU

We recommend 16 vCPUs.

#### Network

Gigabit Ethernet is required for throughput, and low latency is required for easy cluster communication. Latency between the different nodes in a cluster should be similar.

#### Operating System

For DataMiner deployments, we recommend installing OpenSearch on **Ubuntu LTS**, using a version supported by your OpenSearch release. For limited test and staging environments, the [pre-installed DataMiner Virtual Hard Disk](xref:Using_a_pre_installed_DataMiner_Virtual_Hard_Disk) runs OpenSearch on Linux through Windows Subsystem for Linux (WSL).

For information on compatibility between specific OpenSearch versions and operating system versions or builds, refer to the official database vendor documentation.
