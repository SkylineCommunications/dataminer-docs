---
uid: Cloud_connectivity_and_security
description: "Configure DataMiner cloud connectivity and security with HTTPS, WSS, TLS 1.2, secure tokens, and outgoing access to dataminer.services."
keywords: cloud security
---

# Cloud connectivity and security

From version 10.2.0 onwards, a DataMiner System can be connected to dataminer.services to gain access to a wealth of cloud features. Because the cloud means connecting your system to the dangers of the internet, we have built security into the core design of our Cloud Connectivity framework.

In highly secured environments, it is not always possible to set up a direct internet connection. For those scenarios, it is possible to [connect to dataminer.services using a DMZ](xref:Connect_to_cloud_with_DMZ).

In any case, connecting your DataMiner System to dataminer.services is opt-in, meaning DataMiner will not transfer anything to the cloud without an Administrator explicitly enabling this on the DataMiner System.

## Connecting to dataminer.services

To connect your DataMiner System to dataminer.services, please refer to [Connecting your DataMiner System to dataminer.services](xref:Connecting_your_DataMiner_System_to_the_cloud).

dataminer.services is hosted in Microsoft Azure on the following endpoints:

- ``https://*.dataminer.services/``
- ``wss://tunnel.dataminer.services/``

At present, the following IP addresses are used to connect to dataminer.services:

- 52.149.106.174
- 20.50.217.191

In addition, the following reserved addresses should also be accessible, as these may be required in the future:

- 20.31.240.20
- 20.103.147.5

> [!NOTE]
> Since November 2026, the hostnames that previously used 20.31.240.20 (e.g., `api.dataminer.services` and `artifacts.dataminer.services`) use 52.149.106.174. The address 20.31.240.20 remains reserved for dataminer.services.

If you install your DataMiner System with the [DataMiner Installer](xref:Installing_DM_using_the_DM_installer) or by using the [pre-installed DataMiner Virtual Hard Disk](xref:Using_a_pre_installed_DataMiner_Virtual_Hard_Disk) to deploy DataMiner in subscription mode with a Community Edition license, make sure the following IP address is accessible to enable activation, registration, and licensing:

- 20.50.2.83

When emails are sent from dataminer.services, these come from the `dataminer.services` domain.

When you connect your DataMiner System to dataminer.services, a secure connect flow needs to be completed. The administrator needs to authenticate on the DataMiner System and then needs to authenticate towards dataminer.services.

At the end of this flow, a **secure JSON Web Token** is delivered directly from dataminer.services to the DataMiner System, which is used by the DataMiner System to authenticate towards dataminer.services.

- The signature of these JSON Web Tokens is created using the HMAC SHA256 algorithm. The secret is kept in a Key Vault, which is only accessed using Managed Identities.

- Every JSON web token is only valid for 1 week, after which it is automatically renewed using a single-use refresh key.

All communication between the DataMiner System and dataminer.services happens using HTTPS and WSS protocols, both using encrypted TLS connections. TLS version 1.2 or higher is required for all connections.

Only outgoing traffic needs to be allowed through for the domain *.dataminer.services.

> [!NOTE]
>
> - If your DataMiner System uses [Storage as a Service (STaaS)](xref:Setting_up_StaaS), additional hostnames or IP addresses may need to be whitelisted on top of the dataminer.services endpoints and IP addresses listed above, depending on your DataMiner version. For more information, refer to [Hostnames and IP addresses to whitelist](xref:Setting_up_StaaS#hostnames-and-ip-addresses-to-whitelist).
> - Technical details of this implementation may be subject to change, as we regularly review our security implementations.
> - Users can disconnect their system from dataminer.services at any given time. For more information, please refer to [Connecting your DataMiner System to dataminer.services](xref:Connecting_your_DataMiner_System_to_the_cloud).

### Hostnames and IP addresses for a static network configuration

We recommend that your DataMiner Agents resolve `*.dataminer.services` through DNS and that you allow outgoing traffic based on hostnames, for example with a firewall that filters on hostname or by [connecting via a proxy server](xref:Connect_to_cloud_via_proxy). When the IP address of a hostname changes, this kind of setup keeps working without any action from you.

If your DataMiner Agents cannot use DNS and you have to configure static routes or entries in the Windows hosts file, use the following IP addresses:

| Hostname | IP address |
|--|--|
| `api.dataminer.services` | 52.149.106.174 |
| `artifacts.dataminer.services` | 52.149.106.174 |
| `artifact-events.dataminer.services` | 52.149.106.174 |
| `connect.dataminer.services` | 52.149.106.174 |
| `relay.dataminer.services` | 52.149.106.174 |
| `storage.dataminer.services` | 52.149.106.174 |
| `tunnel.dataminer.services` | 52.149.106.174 |
| `<name>.on.dataminer.services` | 52.149.106.174 |
| `eventhub.dataminer.services` | 20.50.217.191 |
| `datacollection.dataminer.services` | 20.50.217.191 |

Other hostnames, such as `dataminer.services`, `global.dataminer.services`, `admin.dataminer.services`, and `catalog.dataminer.services`, are served by Azure Front Door. These hostnames do not have a fixed IP address. Do not add them to the Windows hosts file, as they will not work with any of the IP addresses listed above.

> [!CAUTION]
> A static configuration does not follow changes to the dataminer.services infrastructure. If an IP address changes, features such as deployments from the Catalog and DxM upgrades will stop working until you update your configuration. Changes to these IP addresses are announced in the [dataminer.services change log](xref:dataminer_services_change_log_2026).

## Live Sharing

Users can share a dashboard by clicking the *Start sharing* button in the dashboard menu bar. They can then specify a list of email addresses to share the dashboard with. Those email addresses will receive a link to the shared dashboard.

When the recipients open the link, they will need to authenticate by logging in with the account on dataminer.services linked to that email address, or by creating a dedicated dataminer.services account if they do not have any of the formerly mentioned accounts. After successfully authenticating, the recipient will be directed to the dashboard through the dataminer.services tunnel.

The shared dashboard will show up to date (live) data from the system. No data from the private DataMiner System hosting the dashboard is stored on dataminer.services. The share can be deleted in the same way as it was created. All emailed links will then automatically become unreachable. For more information, please refer to [Sharing a dashboard](xref:Sharing_a_dashboard).

Behind the scenes, DataMiner relies on several defense mechanisms to prevent unauthorized access to the shared dashboards.

### dataminer.services users

When a dashboard is shared, DataMiner will generate a **dataminer.services user** (see [Types of users](xref:Types_of_users)), which is used to view the shared dashboards. These dataminer.services users have randomly generated passwords (17 characters) and can only be used through the DataMiner Cloud Gateway. The passwords for these users are encrypted using the Blowfish algorithm (308-bit key, ECB mode) before being stored. These users are **only granted permissions on the items in the shared dashboard**. For example, if your dashboard contains 2 elements, the resulting dataminer.services user for that shared dashboard will only have read access to those 2 elements. Even if the user sharing the dashboard has access to all elements in the system.

### Web Application Firewall (WAF)

When a dashboard is shared, DataMiner will build a **whitelist based on the API calls** (and their parameters) of the dashboard. For example, consider your dashboard is displaying all active alarms for element "SOC" with Element ID 100 and DataMiner ID 2000. When the dashboard is shared, DataMiner will infer it calls the *GetActiveAlarmsForElement* method with element ID 100 and DataMiner ID 200. If that shared dashboard connection were to suddenly request the active alarms for a different element, or even a different API call, DataMiner would block the request.

## Encryption

All data is encrypted at rest using AES-256 encryption. The keys are managed by our cloud providers, which also control the key rotation schedule. For more information, see [Database security](https://docs.microsoft.com/en-us/azure/cosmos-db/database-security?tabs=sql-api).

## Physical security

Currently, dataminer.services is hosted on Microsoft Azure. For more information, see [Azure physical security](https://docs.microsoft.com/en-us/azure/security/fundamentals/physical-security#physical-security).

## Disaster recovery

All data on dataminer.services is backed up multiple times per day and stored in a geo-redundant setup.
