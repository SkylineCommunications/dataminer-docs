---
uid: Indexing_Database
description: "Discover why you will need an indexing database if you set up DataMiner with self-managed storage instead of the recommended STaaS setup."
---

# Configuring an indexing database

> [!IMPORTANT]
> Using a self-managed storage setup with indexing database is supported but not recommended. Instead, we recommend using [Storage as a Service (STaaS)](xref:STaaS).

If you choose self-managed storage instead of the recommended [Storage as a Service (STaaS)](xref:STaaS) setup, use an OpenSearch indexing database on dedicated Linux machines.

Elasticsearch is no longer supported as of DataMiner 10.7.x and is documented for existing systems only. See [Software support lifecycles](xref:Software_support_life_cycles).

An indexing database is required for many DataMiner features, including:

- [Pattern matching](xref:Pattern_matching)

- [Time-scoped relations](xref:Adding_time_scoped_related_parameters_to_a_trend_graph)

- [DataMiner Object Models (DOM)](xref:DOM)

- [DataMiner Service & Resource Management (SRM)](xref:About_SRM)

- [DataMiner User-Defined APIs](xref:UD_APIs)

- [Specific GQI data sources](xref:Query_data_sources)

A [dedicated clustered storage setup](#dedicated-clustered-storage-setup) always requires indexing, among others to store active and historical alarms and information events.

> [!IMPORTANT]
> Elasticsearch is only supported up to version 6.8. As this version is no longer supported by Elastic, we recommend using OpenSearch instead.

> [!NOTE]
> For information on the system requirements for OpenSearch/Elasticsearch, refer to [DataMiner Compute Requirements](xref:DataMiner_Compute_Requirements).

> [!TIP]
> See also:
>
> - [Securing the OpenSearch database](xref:Security_OpenSearch)
> - [Securing the Elasticsearch database](xref:Security_Elasticsearch)

## Dedicated clustered storage setup

In a dedicated clustered storage setup, an indexing database is **required**. Once you have set up Cassandra or a Cassandra-compatible database for the general system storage, you need to set up one of the following databases as the indexing database:

- [OpenSearch](xref:OpenSearch_database) is supported from DataMiner 10.3.0/10.3.3 onwards. First [install OpenSearch on dedicated Linux machines](xref:Installing_OpenSearch_database), then configure the OpenSearch settings as detailed under [Cassandra database](xref:Configuring_the_database_settings_in_Cube#cassandra-database).

- [Elasticsearch](xref:Elasticsearch_database) is only supported up to Elasticsearch 6.8 and is therefore not recommended. To install Elasticsearch, first [install Elasticsearch on a separate Linux machine](xref:Installing_Elasticsearch_on_separate_Linux_machine), then configure the Elasticsearch settings as detailed under [Cassandra database](xref:Configuring_the_database_settings_in_Cube#cassandra-database).

> [!NOTE]
> [Amazon OpenSearch Service](xref:Amazon_OpenSearch_Service) is also supported from DataMiner 10.3.0 [CU0] up to 10.3.0 [CU8] and from DataMiner 10.3.3 up to 10.3.11, but this is now **deprecated**.

## Storage per DMA

While this is no longer recommended, it is still possible to use a self-managed storage setup with a Cassandra database per DataMiner Agent. In such a setup, you should also install an OpenSearch or Elasticsearch indexing database in order to get access to additional DataMiner features, including User-Defined APIs, DOM, and SRM.

- [OpenSearch](xref:OpenSearch_database) is supported from DataMiner 10.3.0/10.3.3 onwards. First [install OpenSearch on dedicated Linux machines](xref:Installing_OpenSearch_database), then [connect your DMS to the OpenSearch database](xref:Manually_Connecting_DMA_to_Elasticsearch_Cluster).

- [Elasticsearch](xref:Elasticsearch_database) is only supported up to Elasticsearch 6.8 and is therefore not recommended. You can [install Elasticsearch from within DataMiner Cube](xref:Installing_Elasticsearch_via_DataMiner), or you can [install Elasticsearch on a separate Linux machine](xref:Installing_Elasticsearch_on_separate_Linux_machine) like for a dedicated clustered storage setup and then [manually connect your DMA to the database](xref:Manually_Connecting_DMA_to_Elasticsearch_Cluster).

When the database has been deployed, you can [configure the indexing settings](xref:Configuring_DataMiner_Indexing) in DataMiner Cube.
