---
uid: Software_support_life_cycles
keywords: support life cycle, product life cycle, product lifecycle
description: Keep track of the current support lifecycle for DataMiner versions, DataMiner functionality, and third-party software.
---

# Software support lifecycles

## DataMiner support lifecycle policy

If you are following the **Feature Release** track, you always need to **upgrade to the latest version** to get the latest security updates. If you do not want to upgrade to a new Feature Release version but do want to get the latest security updates, you will need to switch to the Main Release track instead.

For the **Main Release** track, the following support is available:

| Version | Regular updates until | Supported until     | *Limited support until* |
|---------|-----------------------|---------------------|-------------------------|
| 10.7.0  | 17 Nov 2028           | **22 Feb 2030**     | *28 Feb 2031*           |
| 10.6.0  | 19 Nov 2027           | **23 Feb 2029**     | *22 Feb 2030*           |
| 10.5.0  | 20 Nov 2026           | **25 Feb 2028**     | *23 Feb 2029*           |
| 10.4.0  | 21 Nov 2025           | **26 Feb 2027**     | *25 Feb 2028*           |
| 10.3.0  | 15 Nov 2024           | **27 Feb 2026**     | *26 Feb 2027*           |

Older versions are no longer supported.

Legend:

- **Regular updates**: Monthly cumulative updates containing fixes and security updates.
- **Supported**: Security updates and critical bug fixes only (as required).
- **Limited support**: Online technical help without software updates for fixes, security updates, or features.

> [!NOTE]
> For security updates with third-party dependencies that are only compatible with a later version of DataMiner, it will be necessary to upgrade to this later version.

> [!TIP]
> See also [DataMiner Main Release vs. Feature Release](xref:DataMiner_MR_vs_FR).

## DataMiner functionality evolution and retirement

The sections below list DataMiner functionality that has reached End of Engineering, End of Support, or End of Life, together with its current status and planned retirement timeline.

> [!IMPORTANT]
> When functionality reaches the End of Support status, starting from DataMiner 10.7, this functionality will be disabled by default. To keep using functionality that is no longer supported, you will need to explicitly enable it using a [soft-launch option](xref:SoftLaunchOptions) **before** you upgrade to a DataMiner version that no longer supports that functionality. Otherwise, a prerequisite check will detect that you are still using the functionality, and you will not be able to upgrade.

> [!TIP]
> For information on the available soft-launch options and about functionality in soft launch that is retired, refer to [Overview of soft-launch options](xref:Overview_of_Soft_Launch_Options).

### End of Engineering

The following features currently have the "End of Engineering" status. They will no longer be updated but are currently still supported.

| Item | Details | Future status |
|------|---------|---------------|
| Connectors: Display columns in tables | The [displayColumn attribute](xref:Protocol.Params.Param.ArrayOptions-displayColumn) should no longer be used in tables. | End of Life to be confirmed. |
| [Device Discovery wizard](xref:Locating_devices_in_your_system_to_add_to_your_DMS) | The discovery feature included in [DataMiner IDP](xref:SolIDP) can be used instead. | End of Support as of DataMiner 10.8.x (Q4 2027). |
| Failover | This feature is getting replaced by [DataMiner Swarming](xref:Swarming). | End of Support to be confirmed. |
| Polling of data in DataMiner web apps | WebSockets will be used instead. | End of Support to be confirmed. |
| SLNetPlugins | These bespoke plugins for SLNet should no longer be used. | End of Support to be confirmed. |
| SLOffload tool | This tool is obsolete and cannot be used in systems with a Cassandra general database. | End of Life as of DataMiner 10.8.x (Q4 2027). |
| SRM Service Info | This object with booking-related service info is no longer needed since SRM 2.0.2 ([RN 40666](xref:SRM_2.0.2#skipservicehandling-automatically-enabled--srmserviceinfo-objects-no-longer-used-id-40666)). | End of Life to be confirmed. |
| Visual overviews in DataMiner web apps | The lightweight version of Visual Overview shown in DataMiner web apps is now considered legacy UI. [Several capabilities](xref:DashboardVisualOverview#unsupported-capabilities) of Visual Overview in Cube are not supported in the web apps. | End of Support to be confirmed. |

### End of Support

The following features currently have the "End of Support" status. They will no longer be updated and are no longer supported.

| Item | Details | Future status |
|------|---------|---------------|
| Asset Manager | End of Support as of DataMiner 10.6.x. Module is being retired. | End of Life to be confirmed. |
| [Atlassian Crowd authentication](xref:Configuring_Atlassian_Crowd_settings#authenticating-dataminer-users-against-an-atlassian-crowd-server) | End of Support as of DataMiner 10.7.x. This type of authentication is deprecated. | End of Life as of DataMiner 10.8.x (Q4 2027). |
| Connectors: [dllName option in QAction options attribute](xref:Protocol.QActions.QAction-options#dllnamenamedll) | End of Support as of DataMiner 10.7.x. This option is superfluous and should no longer be used. | End of Life as of DataMiner 10.8.x (Q4 2027). |
| GQI in SLHelper | End of Support and disabled by default as of DataMiner 10.7.0/10.7.1.<!-- RN 46927 --> Use the [GQI DxM](xref:GQI_DxM) instead. | End of Life to be confirmed. |
| Logger tables with autoincrement option | See [autoincrement](xref:Protocol.Params.Param.ArrayOptions.ColumnOption-type#autoincrement). | End of Life as of DataMiner 10.8.x (Q4 2027). |
| Logger tables of type DirectConnection with a primary key | End of Support as of DataMiner 10.7.x. See [Defining a logger table of type DirectConnection with a primary key](xref:AdvancedLoggerTablesDefiningDirectConnectionTable). | End of Life as of DataMiner 10.8.x (Q4 2027). |
| [Radius authentication](xref:Configuring_RADIUS_settings) | End of Support as of DataMiner 10.7.x. This type of authentication is deprecated and has inherent flaws. We recommend using a different type of authentication instead. | End of Life as of DataMiner 10.8.x (Q4 2027). |

### End of Life

The following features currently have the "End of Life" status. They are no longer available in current DataMiner versions.

| Item | Details |
|------|---------|
| .NET Remoting | End of Life as of DataMiner 10.7.0/10.7.1<!-- RN 47004 -->. To improve security, use gRPC instead. For details, see [DataMiner Agent hardening](xref:DataMiner_hardening_guide#dataminer-agent-hardening). |
| Annotations | Annotations should no longer be used. From DataMiner 10.6.x onwards, this feature is no longer available. |
| Child bookings | End of Life as of DataMiner 10.5.x. Child bookings have been retired, as the same functionality is supported with contributing bookings. |
| Jobs app | End of Life as of DataMiner 10.5.x. |
| Legacy Correlation Engine | End of Life as of DataMiner 10.5.x. This only applies to the legacy System Display Correlation engine. |
| Legacy Reporter & Dashboards | End of Life as of DataMiner 10.7.x.<!-- RN 47135+47136 --> See also: [Verify No Legacy Reports Dashboards](xref:Verify_No_Legacy_Reports_Dashboards). |
| Legacy reservations | The legacy type of reservation used prior to DataMiner 9.5.3/9.6.0 is obsolete and should no longer be used<!--RN 15180-->. Legacy reservations remain available in versions prior to DataMiner 10.6.0 [CU10]/10.7.0/10.7.1, but are no longer available in later versions<!--RN 46936-->. |
| Linking data to *Select* query operator | From DataMiner 10.4.0/10.4.1 onwards, it is no longer possible to link the [Select](xref:GQI_Select) query operator to data. |
| OPC communication | OPC communication should no longer be used in DataMiner connectors. Instead, QActions should be used, for example like in the [Generic OPC Data Access](https://catalog.dataminer.services/details/f2642ea9-9eaa-42f3-880e-816470b06a61) connector. |
| [postPonePortInitialisation](xref:Protocol.Type-communicationOptions#postponeportinitialisation) option | This feature does not work correctly and should no longer be used. End of Life as of DataMiner 10.7.0/10.7.1<!-- RN 46588 -->. |
| Query executor | End of Life as of DataMiner 10.7.x. Tool is being retired. |
| Recurring bookings | End of Life as of DataMiner 10.5.x. Recurring bookings have been retired. Instead, we suggest duplicating the previous occurrence of the booking. |
| [SLScripting as a service](xref:Configuration_of_DataMiner_processes#running-slscripting-as-a-service) | End of Life as of DataMiner 10.7.0/10.7.1<!-- RN 46869 -->. From these versions onwards, SLScripting always runs as a server and can no longer run as a service. |
| Ticketing app | End of Life as of DataMiner 10.6.x. Replaced by the [Ticketing Standard Solution](https://catalog.dataminer.services/details/c132decf-b918-4ee2-be25-1302f41e7705). |
| Use of JScript in QActions | End of Life as of DataMiner 10.7.x. C# should be used instead. JScript in QActions cannot be used on Windows Server 2025. |
| Use of VBScript in QActions | End of Life as of DataMiner 10.7.x. C# should be used instead. |
| Web Services API v0 | From DataMiner 10.1.5 onwards, version 0 of the DataMiner Web Services API is disabled. Users will be required to port any reliant applications to use Web Services API v1. |
| XML storage of SRM resources and profiles | From DataMiner 10.4.0/10.4.1 onwards, SRM resources and profiles must be stored in the indexing database instead of in XML. |

## Third-party software support lifecycle

> [!IMPORTANT]
> As a rule, Skyline supports the third-party software (e.g., Cassandra, OpenSearch) that is currently supported by its vendor. Consequently, when a third-party vendor ends support for a version, DataMiner support for that version also ends.

> [!NOTE]
> For all supported DataMiner versions, we support all Windows versions that Microsoft currently supports.

### End of Engineering

The following features currently have the "End of Engineering" status. They will no longer be updated but are currently still supported.

| Item | Details | Future status |
|------|---------|---------------|
| Oracle offload database | As an alternative, use file offloads together with a bespoke script or tool that offloads these to an Oracle database. | End of Life as of DataMiner 10.8. |
| Support for Cassandra Single | Support will end for setups where each DMA has its own Cassandra database. Instead we recommend switching to [STaaS](xref:STaaS). Though this is not recommended, you can also use [dedicated clustered storage](xref:Dedicated_clustered_storage) instead. | End of Support as of DataMiner 10.8.x (Q4 2027). |

### End of Support

The following features currently have the "End of Support" status. They will no longer be updated and are no longer supported.

| Item | Details | Future status |
|------|---------|---------------|
| Support for Cassandra 3.x | As of DataMiner 10.7.x, support ends for Cassandra 3.x, which is the last Cassandra version that supports Windows. We recommend switching to [STaaS](xref:STaaS) or to [dedicated clustered storage](xref:Dedicated_clustered_storage) with a more recent Cassandra version hosted on Linux. | End of Life to be confirmed. |
| Support for Elasticsearch 6.8 | As Elastic no longer supports Elasticsearch 6.8 (or lower), support for this also ends in DataMiner as of DataMiner 10.7.x. We highly recommend switching to [STaaS](xref:STaaS). Though this is not recommended, you can also use [OpenSearch](xref:OpenSearch_database) instead. | End of Life to be confirmed. |
| Support for MySQL as local database | End of Support as of DataMiner 10.6.x. Existing features will work, but some new features will require [Storage as a Service](xref:STaaS) (recommended) or [dedicated clustered storage](xref:Dedicated_clustered_storage). | End of Life as of DataMiner 10.8.x (Q4 2027). |
| Support for overlays of type 'kml' | As Google has deprecated KML layer support, [KML overlays](xref:Layer_types#overlays-of-type-kml) used in both the [maps component](xref:DashboardMaps) and the [Maps add-on module](xref:About_DMS_Maps) will also no longer be available. We recommend switching to [GeoJSON overlays](xref:Layer_types#overlays-of-type-geojson). | End of Life:<br> - August 2026 for systems running DataMiner versions below 10.5.0 [CU16]/10.6.0 [CU4]/10.6.7<br>- May 2027 for DataMiner 10.5.0 [CU16]/10.6.0 [CU4]/10.6.7 and later |

### End of Life

The following features currently have the "End of Life" status. They are no longer available in current DataMiner versions.

| Item | Details |
|------|---------|
| Support for Amazon Keyspaces Service, Azure Managed Instance for Apache Cassandra Service, and Amazon OpenSearch Service | End of Life as of DataMiner 10.5.x. Support for this feature ended with DataMiner 10.3.0 [CU8]/10.3.11. We recommend switching to [Storage as a Service](xref:STaaS). Note that, though not recommended, using a self-managed OpenSearch database remains supported. |
| Support for Cassandra database on Windows OS | Cassandra databases are no longer supported on Windows. We recommend moving to a Linux system, using [Ubuntu LTS](https://catalog.dataminer.services/details/c6285161-e8c7-4be3-a8b3-20259b20815b). |
| Support for DataMiner Cube running in Internet Explorer/Edge in IE compatibility mode (XBAP) | End of Life as of DataMiner 10.3.x. |
| Support for MSSQL as local database | End of Life as of DataMiner 10.3.x. We recommend switching to [Storage as a Service](xref:STaaS). |
| Support for Visual Studio 2015 | End of Life as of DIS 2.35. DIS will no longer be compatible with this Visual Studio version. |
| Support for Visual Studio 2017 | End of Life as of DIS 2.41. DIS will no longer be compatible with this Visual Studio version. |
| Support for Visual Studio 2019 | End of Life as of DIS 3.0. DIS will no longer be compatible with this Visual Studio version. |
| Two-site redundant indexing clusters | This setup (as mentioned under [Configuring multiple Elasticsearch clusters](xref:Configuring_multiple_Elasticsearch_clusters)) should no longer be used. For optimal redundancy, we recommend switching to [Storage as a Service](xref:STaaS). |

## Overview per DataMiner version

The overview below shows which lifecycle changes apply for each major DataMiner version.

### DataMiner 10.3

- **End of Support – Amazon Keyspaces Service, Azure Managed Instance for Apache Cassandra Service, and Amazon OpenSearch Service**: Support for this feature ended with DataMiner 10.3.0 [CU8]/10.3.11. We recommend switching to [Storage as a Service](xref:STaaS). Note that, though not recommended, using a self-managed OpenSearch database remains supported.
- **End of Support – Annotations**: Should no longer be used from this version onwards.
- **End of Life – DataMiner Cube running in Internet Explorer/Edge in IE compatibility mode (XBAP)**
- **End of Life – MSSQL as local database**: We recommend switching to [Storage as a Service](xref:STaaS).

### DataMiner 10.4

- **End of Life – Linking data to *Select* query operator**: From this version onwards, it is no longer possible to link the [Select](xref:GQI_Select) query operator to data.
- **End of Life – XML storage of SRM resources and profiles**: From this version onwards, SRM resources and profiles must be stored in the indexing database instead of in XML.

### DataMiner 10.5

- **End of Life – Amazon Keyspaces Service, Azure Managed Instance for Apache Cassandra Service, and Amazon OpenSearch Service**: We recommend switching to [Storage as a Service](xref:STaaS). Note that, though not recommended, using a self-managed OpenSearch database remains supported.
- **End of Life – Child bookings**: Child bookings have been retired, as the same functionality is supported with contributing bookings.
- **End of Life – Jobs app**: No longer available from this version onwards.
- **End of Life – Legacy Correlation Engine**: The legacy System Display Correlation engine is no longer available from this version onwards.
- **End of Life – Recurring bookings**: Recurring bookings have been retired. Instead, we suggest duplicating the previous occurrence of the booking.

### DataMiner 10.6

- **End of Life – Annotations**: No longer available from this version onwards.
- **End of Support – Asset Manager**: This module is being retired.
- **End of Life - Legacy reservations**: The legacy type of reservation used prior to DataMiner 9.5.3/9.6.0 is obsolete and should no longer be used<!--RN 15180-->. Legacy reservations remain available in versions prior to DataMiner 10.6.0 [CU10]/10.7.0/10.7.1, but are no longer available in later versions<!--RN 46936-->.
- **End of Support – MySQL as local database**: Existing features will work, but some new features will require [Storage as a Service](xref:STaaS) (recommended) or [dedicated clustered storage](xref:Dedicated_clustered_storage).
- **End of Life – Ticketing app**: Replaced by the [Ticketing Standard Solution](https://catalog.dataminer.services/details/c132decf-b918-4ee2-be25-1302f41e7705).

### DataMiner 10.7

- **End of Life – .NET Remoting**: To improve security, gRPC must be used instead of .NET Remoting. For details, see [DataMiner Agent hardening](xref:DataMiner_hardening_guide#dataminer-agent-hardening).
- **End of Support - [Atlassian Crowd authentication](xref:Configuring_Atlassian_Crowd_settings#authenticating-dataminer-users-against-an-atlassian-crowd-server)**: This type of authentication is deprecated.
- **End of Support - Cassandra 3.x**: Support ends for Cassandra 3.x, which is the last Cassandra version that supports Windows. We recommend switching to [STaaS](xref:STaaS) or to [dedicated clustered storage](xref:Dedicated_clustered_storage) with a more recent Cassandra version hosted on Linux.
- **End of Engineering - Cassandra Single**: Support will end for setups where each DMA has its own Cassandra database. Instead we recommend switching to [STaaS](xref:STaaS). Though this is not recommended, you can also use [dedicated clustered storage](xref:Dedicated_clustered_storage) instead.
- **End of Engineering – Connectors: Display columns in tables**: The [displayColumn attribute](xref:Protocol.Params.Param.ArrayOptions-displayColumn) should no longer be used in tables.
- **End of Support – Connectors: [dllName option in QAction options attribute](xref:Protocol.QActions.QAction-options#dllnamenamedll)**: This option is superfluous and should no longer be used.
- **End of Engineering – [Device Discovery wizard](xref:Locating_devices_in_your_system_to_add_to_your_DMS)**: The discovery feature included in [DataMiner IDP](xref:SolIDP) can be used instead.
- **End of Support – Elasticsearch 6.8**: As Elastic no longer supports Elasticsearch 6.8 (or lower), support for this also ends in DataMiner. We highly recommend switching to [STaaS](xref:STaaS). Though this is not recommended, you can also use [OpenSearch](xref:OpenSearch_database) instead.
- **End of Engineering – Failover**: This feature will be replaced by [Swarming](xref:Swarming).
- **End of Support – GQI in SLHelper**: The [GQI DxM](xref:GQI_DxM) should be used instead.
- **End of Life – Legacy Reporter & Dashboards**: No longer available from this version onwards. Use the [new DataMiner Dashboards app](xref:newR_D) instead.
- **End of Life - Legacy Reservations**: The legacy type of reservation used prior to DataMiner 9.5.3/9.6.0 is obsolete and should no longer be used<!--RN 15180-->. Legacy reservations remain available in versions prior to DataMiner 10.6.0 [CU10]/10.7.0/10.7.1, but are no longer available in later versions<!--RN 46936-->.
- **End of Support – Logger tables with [autoincrement](xref:Protocol.Params.Param.ArrayOptions.ColumnOption-type#autoincrement) option**
- **End of Support – [Logger tables of type DirectConnection with a primary key](xref:AdvancedLoggerTablesDefiningDirectConnectionTable)**
- **End of Engineering – Oracle offload database**: As an alternative, use file offloads together with a bespoke script or tool that offloads these to an Oracle database.
- **End of Engineering – Polling of data in DataMiner web apps**: WebSockets will be used instead.
- **End of Life - [postPonePortInitialisation](xref:Protocol.Type-communicationOptions#postponeportinitialisation) option**: This feature does not work correctly and should no longer be used. Removed from SLProtocol in DataMiner 10.7.0/10.7.1<!-- RN 46588 -->.
- **End of Life - Query executor**: No longer available from this version onwards.
- **End of Support – [Radius authentication](xref:Configuring_RADIUS_settings)**: This type of authentication is deprecated and has inherent flaws. We recommend using a different type of authentication instead.
- **End of Engineering – SLOffload tool**: This tool is obsolete and cannot be used in systems with a Cassandra general database.
- **End of Engineering – SLNetPlugins**: These bespoke plugins for SLNet should no longer be used.
- **End of Life - [SLScripting as a service](xref:Configuration_of_DataMiner_processes#running-slscripting-as-a-service)**: From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46869 -->, SLScripting always runs as a server and can no longer run as a service.
- **End of Engineering – SRM Service Info**: This object with booking-related service info is no longer needed since SRM 2.0.2 ([RN 40666](xref:SRM_2.0.2#skipservicehandling-automatically-enabled--srmserviceinfo-objects-no-longer-used-id-40666)).
- **End of Life – Two-site redundant indexing clusters**: This setup (as mentioned under [Configuring multiple Elasticsearch clusters](xref:Configuring_multiple_Elasticsearch_clusters)) should no longer be used. For optimal redundancy, we recommend switching to [Storage as a Service](xref:STaaS).
- **End of Life – Use of JScript in QActions**: C# should be used instead. JScript in QActions cannot be used on Windows Server 2025.
- **End of Life – Use of VBScript in QActions**: C# should be used instead.
- **End of Engineering – Visual overviews in DataMiner web apps**: The lightweight version of Visual Overview shown in DataMiner web apps is now considered legacy UI. [Several capabilities](xref:DashboardVisualOverview#unsupported-capabilities) of Visual Overview in Cube are not supported in the web apps.

### DataMiner 10.8

- **End of Life - [Atlassian Crowd authentication](xref:Configuring_Atlassian_Crowd_settings#authenticating-dataminer-users-against-an-atlassian-crowd-server)**: This type of authentication is deprecated.
- **End of Support – Cassandra Single**: Support will end for setups where each DMA has its own Cassandra database. Instead we recommend switching to [STaaS](xref:STaaS). Though this is not recommended, you can also use [dedicated clustered storage](xref:Dedicated_clustered_storage) instead.
- **End of Life – Connectors: [dllName option in QAction options attribute](xref:Protocol.QActions.QAction-options#dllnamenamedll)**
- **End of Support – [Device Discovery wizard](xref:Locating_devices_in_your_system_to_add_to_your_DMS)**: The discovery feature included in [DataMiner IDP](xref:SolIDP) can be used instead.
- **End of Life – [Logger tables of type DirectConnection with a primary key](xref:AdvancedLoggerTablesDefiningDirectConnectionTable)**
- **End of Life – Logger tables with [autoincrement](xref:Protocol.Params.Param.ArrayOptions.ColumnOption-type#autoincrement) option**
- **End of Life – MySQL as local database**: You will need to switch to [Storage as a Service](xref:STaaS) (recommended) or [dedicated clustered storage](xref:Dedicated_clustered_storage).
- **End of Life – Oracle offload database**: As an alternative, use file offloads together with a bespoke script or tool that offloads these to an Oracle database.
- **End of Life – [Radius authentication](xref:Configuring_RADIUS_settings)**
- **End of Life – SLOffload tool**: This tool is obsolete and cannot be used in systems with a Cassandra general database.
