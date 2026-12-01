---
uid: UD_APIs_UserDefinableApiEndpoint
description: "Learn how the DataMiner UserDefinableApiEndpoint DxM routes API requests, applies rate limits, configures HTTPS, and manages older IIS rewrite rules."
---

# DataMiner UserDefinableApiEndpoint DxM

*DataMiner UserDefinableApiEndpoint* is an extension module that runs an ASP.NET Core web API and handles incoming API triggers. For token-based triggers, it sends requests to DataMiner Agents in a round-robin manner. User-context triggers are handled locally by the DataMiner Agent that receives the request and are not load balanced across the DataMiner System.

> [!CAUTION]
> Although [rate limiting](xref:UD_APIs_Objects_ApiToken#ratelimit) is available, it is not a complete protection against unwanted traffic. You should also protect the endpoint with a firewall or other network security measure that allows requests only from trusted IP addresses or networks.

## Installing the DxM

Even though this is an extension module, it follows the release cycle of DataMiner. This means that when you install a **general DataMiner upgrade package**, this module will also be automatically installed and updated on each DMA in your DMS.

If for some reason this extension module is uninstalled, the User-Defined APIs feature will become unavailable. If this happens, or if the installation somehow becomes corrupted, you can install the extension module using the **MSI installer** located in `C:\Skyline DataMiner\Tools\ModuleInstallers\DataMiner UserDefinableApiEndpoint <VERSION>.msi`. You will need Administrator rights for this.

> [!IMPORTANT]
> Downgrading DataMiner will not automatically downgrade the *UserDefinableApiEndpoint* DxM. This means that a **downgrade could result in incompatibility** between DataMiner and the extension module. To downgrade the *UserDefinableApiEndpoint* DxM, first uninstall the installed version, and then install the lower version. Do not just run the installer of the lower version without uninstalling first, as this may corrupt your installation.

### Versions

Below you can find a list of all the *UserDefinableApiEndpoint* DxM versions and their requirements.

- **Required .NET version**: The .NET version that is required to run the DxM.

- **Compatible with DataMiner version**: The DataMiner version range that this DxM version is compatible with. Note that an older DxM version may not have the new features that were added in later versions, but it will include the core API functionality.

- **Installed with DataMiner version**: The DataMiner version where the installer for this DxM version was first available. You can use this to know what the best matching DxM version is for a DataMiner Agent.

| DxM version | Required .NET version | Compatible with DataMiner versions | Installed with DataMiner version                           |
|-------------|-----------------------|------------------------------------|------------------------------------------------------------|
| 1.0.2       | .NET 5                | 10.3.6 to 10.3.7                   | 10.3.5 (preview - Feature Release only)                    |
| 1.1.0       | .NET 5                | 10.3.6 to 10.3.7                   | 10.3.6 (Feature Release only)                              |
| 1.1.1       | .NET 6                | 10.3.6 to 10.3.7                   | 10.3.7 (Feature Release only)                              |
| 2.0.0       | .NET 6                | 10.3.8 to 10.3.12                  | 10.3.8 (Feature Release only)                              |
| 2.0.2       | .NET 6                | 10.3.8 to 10.3.12                  | 10.3.9 (Feature Release only)                              |
| 3.1.0       | .NET 6                | 10.4.0+                            | 10.4.1 (Feature Release only)                              |
| 3.2.0       | .NET 6                | 10.4.0+                            | 10.4.0/10.4.3                                              |
| 3.2.3       | .NET 8<!--RN 40303--> | 10.4.0+                            | 10.4.9 (Feature Release only)                              |
| 3.2.4       | .NET 8                | 10.4.0+                            | 10.4.10 (Feature Release only)                             |
| 3.3.0       | .NET 8                | 10.4.0+                            | 10.4.0 [CU10]/10.4.12/10.5.0<!--RN 40797--><!--RN 41466--> |
| 3.3.1       | .NET 8                | 10.4.0+                            | 10.5.0 [CU12]/10.5.6                                       |
| 3.5.0       | .NET 8                | 10.4.0+                            | 10.5.12/10.6.0                                             |
| 3.6.0       | .NET 8                | 10.4.0+                            | 10.6.1 (Feature Release only)                              |
| 3.7.0       | .NET 8                | 10.4.0+                            | 10.6.7 (Feature Release only)                              |
| 3.8.0       | .NET 8                | 10.4.0+                            | 10.6.8 (Feature Release only)                              |
| 3.11.0      | .NET 10               | 10.4.0+                            | 10.6.10 (Feature Release only)                             |
| 3.12.1      | .NET 10               | 10.4.0+                            | 10.5.0 [CU20]/10.6.0 [CU8]/10.6.11                         |
| 4.0.0       | .NET 10               | 10.5.0+ (with API Gateway 0.11)    | 10.6.0 [CU10]/10.7.0/10.7.1                                |
| 4.1.0       | .NET 10               | 10.5.0+                            | 10.6.0 [CU11]/10.7.0/10.7.2<!-- RN 47270 -->               |

> [!NOTE]
>
> - Versions not listed above were not released in official DataMiner upgrade packages.
> - As of .NET 8, DataMiner no longer installs .NET automatically. Manually install the [ASP.NET Core Runtime Hosting Bundle](https://dotnet.microsoft.com/en-us/download/dotnet) available for the .NET version that matches your DxM version.

## Consulting logging for the DxM

For logging of **core functionality errors** of the extension module, consult the logging in the following location:

`%ProgramData%\Skyline Communications\DataMiner UserDefinableApiEndpoint\Logs`

User errors, such as an empty route, are not included in this, as the exception passed to the user should give enough info. ASP.NET logging is managed by the Microsoft loglevel in the appsettings.

Logging related to the **installation** is placed in that same folder in the file `UserDefinableApiEndpointInstaller.txt`.  Only the logging of the last installation is kept.

The *UserDefinableAPIEndpoint* DxM uses **NATS** to communicate with DataMiner. If there are issues and the logging contains errors related to NATS, refer to [Troubleshooting – NATS](xref:Investigating_NATS_Issues).

## Configuring HTTPS

From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards<!-- RN 47107 -->, HTTPS is the only officially supported protocol. Earlier versions of the *UserDefinableApiEndpoint* DxM support HTTP, and HTTP may continue to work for a limited time after an upgrade to one of these versions. However, HTTP exposes the bearer token and may be blocked in a future version.

For more information on how to set this up, see [Setting up HTTPs on a DMA](xref:Setting_up_HTTPS_on_a_DMA).

## Configuring the DxM

The extension module has a configuration file with some settings that are set to default values. It is important that you customize this configuration to match the needs for your API, by creating a custom configuration file of your own.

The default configuration file can be found in the following location: `%programfiles%\Skyline Communications\DataMiner UserDefinableApiEndpoint\appsettings.json`

> [!IMPORTANT]
> If you want to make changes to the configuration, create an *appsettings.custom.json* file within the same folder. This will prevent your settings from being overwritten by an upgrade. If you change the settings in *appsettings.json*, this will work, but your changes will be overwritten as soon as you upgrade DataMiner.

In this file, add the setting or settings that you want to override, with your custom value. The following main blocks of settings are available:

- [Kestrel](#kestrel)
- [API Gateway registration](#api-gateway-registration)
- [IIS rewrite rule](#iis-rewrite-rule)
- [Serilog](#serilog)
- [UserDefinableAPIs](#userdefinableapis)

> [!IMPORTANT]
> When you have customized the settings, you will need to restart the *DataMiner UserDefinableApiEndpoint* service.

For example, to change the setting *MessageBrokerTimeOutSeconds* to a higher value, create an *appsettings.custom.json* file with the following content and then restart the service:

```json
{
  "UserDefinableAPIs": {
    "MessageBrokerTimeOutSeconds": 500
  }
}
```

### Kestrel

#### EndPoints

This contains the endpoint where the *UserDefinableApiEndpoint* DxM will be run. You can change the port here.

For example, this is the default configuration:

```json
{
  "Kestrel": {
    "Endpoints": {
      "Http": {
        "Url": "http://localhost:5002"
      }
    }
  }
}
```

#### Limits

It is possible to restrict the number of open connections. By default, the DxM will allow 100 concurrent connections, but you can customize this number here.

For example, this is the default configuration:

```json
{
  "Kestrel": {
    "Limits": {
      "MaxConcurrentConnections": 100
    }
  }
}
```

### API Gateway registration

From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards<!-- RN 47107 -->, HTTPS requests are routed through the [DataMiner APIGateway](xref:DataMinerCoreModules#apigateway) DxM. The API Gateway applies a rate limit to all user-defined API triggers.

By default, the API Gateway allows up to 6,000 requests per minute across all `/api/custom` routes on a DataMiner Agent. When the limit is exceeded, the API Gateway returns an HTTP `429 Too Many Requests` response. This limit applies to all requests sent through the API Gateway. For token-based triggers, it applies in addition to the per-token [rate limit](xref:UD_APIs_Objects_ApiToken#ratelimit).

From DataMiner 10.6.0 [CU11]/10.7.0/10.7.2 onwards<!-- RN 47268 -->, user-context requests sent through the API Gateway are not subject to per-token rate limiting, but they still count toward the API Gateway rate limit.

To customize this limit, set `RateLimitPerMinute` in *appsettings.custom.json* to a value greater than `0`:

```json
{
  "ApiGatewayRegistration": {
    "RateLimitPerMinute": 6000
  }
}
```

### IIS rewrite rule

Older versions of the *UserDefinableApiEndpoint* DxM rely on an IIS rewrite rule to route incoming HTTP(S) requests. The rule's management depends on the DataMiner version:

- **From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards**: No rewrite rule is required. Requests are routed through the API Gateway.
- **In Feature Release versions from DataMiner 10.6.10 up to, but not including, 10.7.1**: The endpoint process managed the rewrite rule and automatically repaired any issues.
- **In earlier versions that use an IIS rewrite rule**: The installer created and repaired the rule during installation or upgrade.

#### Automatic rewrite rule management

In Feature Release versions from DataMiner 10.6.10 up to, but not including, 10.7.1, the *UserDefinableApiEndpoint* service owns the IIS rewrite rule named `Reroute User Definable APIs`. The rule is created when the service starts and checked at a configurable interval while the service is running. If the rule is missing, disabled, duplicated, or altered, the service restores a single enabled rule with the expected configuration.

The managed rule matches requests under `/api/custom` and forwards them to the local HTTP port configured for Kestrel. When you change the Kestrel HTTP port in *appsettings.custom.json*, restart the service. The service then updates the rewrite target automatically, so you do not need to edit the rule manually in IIS.

The service repairs the rule when any of the following applies:

- The rule is missing, disabled, or duplicated.
- Request matching has been changed or removed.
- Processing, conditions, or the rewrite action have been changed in a way that can affect routing.
- The rewrite target points to the wrong local port or URL.

The service also checks the `web.config` file in the API folder at `C:\Skyline DataMiner\Webpages\API\Web.config` by default. It removes a `<remove>` entry or a `<rule>` entry with the exact name `Reroute User Definable APIs` when the entry suppresses or redefines the inherited rule. Other rewrite rules and configuration remain in place. To skip this folder-level check, set `ApiWebConfigPath` to an empty string.

The following settings are available under `IisRewriteRule`:

| Setting | Default value | Description |
|--|--|--|
| `SiteName` | `Default Web Site` | The IIS site that contains the managed rewrite rule. |
| `ApiWebConfigPath` | `C:\Skyline DataMiner\Webpages\API\Web.config` | The `web.config` file in the API folder to check for entries that suppress or redefine the managed rule. |
| `CheckIntervalInSeconds` | `900` | The interval, in seconds, between rewrite rule checks. |
| `DisableChecks` | `false` | Disables rewrite rule validation and repair when set to `true`. |

For example:

```json
{
  "IisRewriteRule": {
    "SiteName": "Default Web Site",
    "ApiWebConfigPath": "C:\\Skyline DataMiner\\Webpages\\API\\Web.config",
    "CheckIntervalInSeconds": 900,
    "DisableChecks": false
  }
}
```

The service reports the current rewrite rule state in the logging and publishes it in the DxM status.

| Status | Description |
|--|--|
| `Unknown` | The service has not performed a check yet. |
| `Healthy` | The latest check succeeded, either without changes or after a repair. |
| `Degraded` | The service could not check or repair the rule, for example because the IIS site is missing, the configuration is invalid, or the service account does not have the required access. |
| `Disabled` | Rewrite rule checks are disabled through `DisableChecks`. |

The service logs an informational message when the rule is first confirmed as healthy or when a problem is repaired. It logs an error when a check or repair fails. Repeated successful checks or repeated instances of the same failure use debug-level logging.

In Feature Release versions from DataMiner 10.6.10 up to, but not including, 10.7.1, the running endpoint service creates and repairs the rule instead of an installer custom action. During a major upgrade, the installer leaves the rule in place so the service can continue to maintain it. The installer removes the managed rule only during a full uninstall.

#### Configuring the rewrite rule for older versions

In versions where the installer manages the rewrite rule, the installer does not maintain the rule while the service is running. If you specify a custom Kestrel port in *appsettings.custom.json*, update the rewrite target manually:

1. Open `Internet Information Services (IIS) Manager`.

1. In the *Connections* pane on the left, expand the top node and *Sites* node until you see *Default Web Site*.

1. Select *Default Web Site* and then double-click *URL Rewrite* on the right.

   ![IIS Manager 1](~/dataminer/images/UDAPIS_IIS_RewriteRule_1.jpg)

1. Select the *Reroute User Definable APIs* rewrite rule and click *Edit* in the pane on the right.

   ![IIS Manager 2](~/dataminer/images/UDAPIS_IIS_RewriteRule_2.jpg)

1. Under *Action*, in the *Rewrite URL* box, change the default port (5002) to the port you want to use.

   ![IIS Manager 3](~/dataminer/images/UDAPIS_IIS_RewriteRule_3.jpg)

1. Click *Apply*.

### Serilog

Serilog is the logging service used for *UserDefinableApiEndpoint*. Here you can change where the log files should be located, how big they can get, and how many files should be kept. You can also change the default log levels.

By default, a log file has a maximum size of 5 MB, and at most 3 files will be kept. When there are 3 files already and a new file needs to be created, the oldest file will be removed.

For example, this is the default configuration:

```json
{
  "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Default": "Debug",
        "System": "Information",
        "Microsoft": "Information"
      }
    },
    "WriteTo": [
      {
        "Name": "Console"
      },
      {
        "Name": "File",
        "Args": {
          "path": "%ProgramData%\\Skyline Communications\\DataMiner UserDefinableApiEndpoint\\Logs\\UserDefinableApiEndpoint.txt",
          "fileSizeLimitBytes": 5000000,
          "rollOnFileSizeLimit": true,
          "retainedFileCountLimit": 3
        }
      }
    ],
    "Enrich": [ "FromLogContext" ]
  },
}
```

### UserDefinableAPIs

This section contains options specific to this DxM module:

- **NatsSubject**: The subject used for internal NATS messaging. This should not be changed.

  > [!NOTE]
  > From DataMiner 10.3.7 onwards, NatsSubject is an optional setting.

- **MessageBrokerTimeOutSeconds**: The time the message broker (sending the NATS trigger to SLNet) will wait for a response before it times out.

  By default, this is set to 90 seconds (i.e., 1.5 minutes). If you increase this value and you are using a DataMiner version prior to 10.6.0 [CU10]/10.7.0/10.7.1, you will also need to [increase the timeout in IIS](#changing-the-timeout-prior-to-dataminer-1060-cu1010701071-only).

- **SessionConfigPath**: Optional. The path to the NATS config file. The default configuration will be used when this is not filled in.

- **CredentialsConfigPath**: Optional. The path to the credentials file (.creds) used to connect to the NATS message bus. The default credentials will be used when this is not filled in.

- **RateLimitNotificationIntervalSeconds**: Optional. The cooldown time before the endpoint will notify DataMiner when a rate limit is exceeded. Set to 60 seconds by default.

For example, this is the default configuration:

```json
{
  "UserDefinableAPIs": {
    "MessageBrokerTimeOutSeconds": 90
  }
}
```

#### Changing the timeout (prior to DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 only)

Prior to DataMiner 10.6.0 [CU10]/10.7.0/10.7.1, if you increase the `MessageBrokerTimeOutSeconds` setting, you also need to increase the IIS timeout for proxied requests. From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards, requests are no longer routed through IIS, so no additional IIS configuration is needed.

IIS has a timeout set to 120 seconds (2 minutes). When you increase the **MessageBrokerTimeOutSeconds** as mentioned above, you will also need to increase this timeout in IIS.

> [!NOTE]
> The timeout in IIS should be longer than the **MessageBrokerTimeOutSeconds**, so that there is a margin.

You can change the timeout in IIS as follows:

1. Open the *Internet Information Services (IIS) Manager* app in Windows.

1. In the pane on the left, select the server. This should be the top item in the tree.

1. In the center pane, double-click *Application Request Routing Cache*.

1. In the pane on the right, under *Proxy*, click *Server Proxy Settings*.

1. Specify the timeout value in seconds in the *Time-out (seconds)* box.

   ![IIS time-out 3](~/dataminer/images/UDAPIS_IIS_TimeOut.jpg)

1. Click *Apply*.
