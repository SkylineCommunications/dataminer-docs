---
uid: UD_APIs_Troubleshooting
description: "Troubleshoot User-Defined APIs by checking endpoint logs, request routing, service health, NATS communication, and DxM compatibility."
---

# Troubleshooting User-Defined APIs

> [!TIP]
> See also [Bad and best practices](xref:UD_APIs_Bad_and_Best_Practices)

## Logging

In case you get an error while triggering an API, defining an API, or installing the endpoint, you may find more info in the logging. These are the main log files:

- In the folder `C:\ProgramData\Skyline Communications\DataMiner UserDefinableApiEndpoint\Logs\`:
  - *UserDefinableApiEndpoint.txt* contains logs from the UserDefinableApiEndpoint DxM. This could include why it was unable to handle an HTTP request and forward it to the manager in SLNet. There may be multiple files with a number appended to them. The file with the highest number is the latest.
  - *UserDefinableApiEndpointInstaller.txt* contains logs from the installation of the DxM if it is installed by a DataMiner upgrade package or via the command line. This will not contain additional logs when you use the dedicated installer for the DxM. A small subset of these log lines will also be available in the *progress.log* DataMiner upgrade package log file and will be displayed during the upgrade.
- The file *SLUserDefinableApiManager.txt* in the `C:\Skyline DataMiner\Logging\` folder contains logging related to the manager in SLNet that manages the CRUD actions on API tokens/definitions and the API triggers.
- From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards<!-- RN 47107 -->, logs for [DataMiner APIGateway](xref:DataMinerCoreModules#apigateway) are available in the folder `C:\ProgramData\Skyline Communications\DataMiner APIGateway\Logs\`. This DxM routes HTTPS requests to the endpoint.

> [!TIP]
> You can also find these log files (except the *UserDefinableApiEndpointInstaller* log file) on the [*Logging* > *DataMiner* page](xref:DataMiner_logging) in the DataMiner Cube System Center.

> [!NOTE]
> For token-based triggers, when there are more than two Agents in a DMS, triggers arriving on an endpoint may be handled by a different DataMiner Agent than the one that received the HTTP request. Keep this in mind when checking the logs. The JSON error responses returned by the endpoint should include a *faultingNode* field that indicates the ID of the DataMiner Agent that handled the request. User-context triggers, in contrast, are handled locally by the Agent that receives the request and are not load balanced across the DataMiner System.

## Information events

An information event will be generated for every create, update, and delete action for an API token or definition. These information events include the following details:

- **API token**: The name, the token ID, and the user who executed the action.
- **API definition**: The URL route, the definition ID, and the user who executed the action.

## Request flow

Below, you can find the request flow when a trigger comes in. This may help you during troubleshooting.

### [From DataMiner 10.6.0 \[CU10\]/10.7.0/10.7.1 onwards](#tab/from-dataminer-1071)

<!-- RN 47107 -->

```mermaid
flowchart LR
client("User") -- "HTTPS request" --> a
subgraph "Core Module"
    a("DataMiner APIGateway")
end
subgraph "Core Module"
    a -- "HTTP request" --> c("UserDefinableApiEndpoint\nDxM")
end
subgraph "Core DataMiner"
    c -- NATS --> d("UserDefinableApiManager\n(SLNet.exe)")
    d -- IPC --> e("SLAutomation.exe")
end
```

### [In earlier DataMiner versions](#tab/earlier-dataminer-versions)

```mermaid
flowchart LR
client("User") -- "HTTP(S) request" --> a
subgraph "IIS"
    a("IIS") --> b("Rewrite Rule")
end
subgraph "Core Module"
    b -- HTTP request --> c("UserDefinableApiEndpoint\nDxM")
end
subgraph "Core DataMiner"
    c -- NATS --> d("UserDefinableApiManager\n(SLNet.exe)") 
    d -- IPC --> e("SLAutomation.exe")
end
```

***

## IIS rewrite rule

For DataMiner versions prior to 10.6.0 [CU10]/10.7.0/10.7.1<!-- RN 47107 -->, IIS uses a rewrite rule to route requests to the endpoint. If API requests fail for these versions, check `UserDefinableApiEndpoint.txt` for rewrite rule validation or repair errors. For details about the rule configuration and `RewriteRuleHealthInfo` statuses, see [IIS rewrite rule](xref:UD_APIs_UserDefinableApiEndpoint#iis-rewrite-rule). Common causes include:

- The configured IIS site does not exist.
- The Kestrel HTTP URL or the IIS configuration is invalid.
- The service account does not have the required access.
- The API folder `web.config` cannot be read or updated.

## Installer-based checks in older versions

In DataMiner versions prior to 10.6.10 on the Feature Release track or 10.6.0 [CU10]//10.7.0 on the Main Release track<!-- RN 46143 --><!-- RN 47107: 10.6.0 CU10 -->, the installer creates and validates the IIS rewrite rule during installation or upgrade. It does not continue checking the rule while the endpoint service is running. If you change the Kestrel port, you have to update the rewrite rule manually. See [Configuring the rewrite rule for older versions](xref:UD_APIs_UserDefinableApiEndpoint#configuring-the-rewrite-rule-for-older-versions).

- **Found rewrite rule, but it has inconsistencies:**

  The log lines below this message identify the inconsistencies. The rewrite rule forwards requests received on port 80 or 443 to the UserDefinableApiEndpoint DxM, so its target port must match the port configured in the DxM settings.

- **Port X is in use, this will cause the IIS rewrite rule to be disabled and User Definable APIs to be unusable.**

  When no rewrite rule is found, the installer creates one. If the installer detects that another process is using the configured port, it creates the rule in a disabled state to avoid routing requests to an unknown process. Configure the other process or the DxM to use a different port, then enable the rewrite rule with the matching port.

## Installation issues

The errors in this section can be generated when the UserDefinableApiEndpoint DxM is installed via a DataMiner upgrade package. These will be visible in the upgrade log during the upgrade and also in the `UserDefinableApiEndpoint.txt` log file as mentioned above under [Logging](#logging).

- **Could not find AspNetCore installed on this system**

  The required ASP.NET Core version must be installed, depending on the [DxM version](xref:UD_APIs_UserDefinableApiEndpoint#versions). DataMiner should install ASP.NET Core 6 automatically, but in case this failed or in case it has been removed, the installer will generate this error. Other .NET versions must be installed manually.

  To fix this:

  1. Go to the [.NET download page](https://dotnet.microsoft.com/en-us/download/dotnet).

  1. Click the name of the .NET version that matches your DxM version.

     > [!NOTE]
     > To find the .NET version that matches your DxM version, see [Versions](xref:UD_APIs_UserDefinableApiEndpoint#versions).

  1. Under *ASP.NET Core Runtime x.x.x*, select *Hosting Bundle*.

  1. On the DMA, go to the folder `C:\Skyline DataMiner\Tools\ModuleInstallers\` and run the installer `DataMiner UserDefinableApiEndpoint X.X.X.X.msi`.

- **Files are still locked after 60 seconds. Continuing installation, but this may fail. Processes locking the files:**

  When the DxM is upgraded or automatically repaired during the execution of a DataMiner upgrade package, it can occur that the files in question are locked. This prevents the installer from continuing until they are unlocked. The installer will log a message if this is the case, and it will continuously check every 5 seconds for a maximum of 60 seconds until the files are unlocked. If they are still locked, this message is logged, and the installer will try to continue. This may result in files not being copied, and other errors may occur. The log lines mentioned should contain the names of the process or processes that are locking the files. You may need to terminate these and try the upgrade again.

- **Service 'DataMiner UserDefinableApiEndpoint' failed to start. Verify that you have sufficient privileges to start system services.**

  This is a generic error message that can have multiple causes, often related to incorrect .NET installation. Make sure you have installed the ASP.NET Core Runtime Hosting Bundle of the .NET version that matches your DxM version:

  1. Go to the [.NET download page](https://dotnet.microsoft.com/en-us/download/dotnet).

  1. Click the name of your preferred .NET version.

  1. Under *ASP.NET Core Runtime x.x.x*, select *Hosting Bundle*.

  > [!NOTE]
  > To find the .NET version that matches your DxM version, see [Versions](xref:UD_APIs_UserDefinableApiEndpoint#versions).

## Issues when triggering user-defined APIs

- **Access to XXX at 'XXX' from origin 'XXX' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.**

  For safety reasons, user-defined APIs do not set CORS headers<!-- RN 36727 -->. It is not safe to use a user-defined API from a web client. See [Triggering an API](xref:UD_APIs_Triggering_an_API#cors).

- **Error code 1001 is returned while the NATS connection looks fine.**

  When you receive the 1001 error when triggering a user-defined API, and the NATS connection of the UserDefinableApiEndpointApi DxM looks fine according to the logging, make sure that the DxM version is compatible with the DMS version. The DMA might have been temporarily upgraded to a higher version, causing a newer incompatible version of the DxM to still be installed after the downgrade. For more info, look for "Make sure the version of the UserDefinableApiEndpoint DxM is compatible with the DMA" in the [general checks](#general-checks) below.

- **Request fails with status code 400 after 29 seconds.**

  If your request returns a 400 Bad Request after about 29 seconds, this is likely to be caused by the cloud URL proxy aborting calls that run longer than this limit. When the `.on.dataminer.services` cloud host URL is used, API calls have a maximum execution time of 29 seconds. Make sure your API script completes well within this window to allow enough time for processing and data transfer overhead.

- **Plain HTTP requests fail, but HTTPS requests succeed.**

  From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards, HTTPS is the only officially supported protocol. Existing installations may still accept unsecured HTTP requests through the legacy IIS rewrite rule for a limited time, but these requests expose the bearer token and are not recommended.

### General checks

If issues occur when you trigger a user-defined API, follow the steps below to resolve them.

1. For DataMiner versions prior to 10.6.0 [CU10]/10.7.0/10.7.1, check the [IIS rewrite rule section](#iis-rewrite-rule) and `UserDefinableApiEndpoint.txt` for validation or repair errors.

1. For DataMiner versions prior to 10.6.0 [CU10]/10.7.0/10.7.1, make sure **bindings are created in IIS**.

   To be able to trigger a user-defined API, you need to make sure one or more bindings are defined in IIS alongside the rewrite rule:

   1. Open the *Internet Information Services (IIS) Manager* app in Windows.

   1. In the pane on the left, select *Sites* > *Default Web Site*.

   1. In the pane on the right, under *Edit Site*, click *Bindings*

   1. In the pop-up window, check the bindings. If necessary, create a binding for HTTP and/or HTTPS, and select the certificate, IP address, or hostname. For more information, see [Setting up HTTPs on a DMA](xref:Setting_up_HTTPS_on_a_DMA).

1. For DataMiner versions prior to 10.6.0 [CU10]/10.7.0/10.7.1, make sure **proxy is enabled in IIS**.

   1. Open the *Internet Information Services (IIS) Manager* app in Windows.

   1. In the pane on the left, select the server. This should be the top item in the tree.

   1. In the center pane, double-click *Application Request Routing Cache*.

   1. In the pane on the right, under *Proxy*, click *Server Proxy Settings*.

   1. Make sure that the top checkbox *Enable proxy* is selected.

1. From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards, make sure the *DataMiner APIGateway* service is running.

1. Make sure the **UserDefinableApiEndpoint DxM is running**.

   The UserDefinableApiEndpoint DxM should always be running. To check this, open Windows Task Manager and check whether the process called *DataMiner UserDefinableApiEndpoint* is running. You can also check the *Services* tab to see if the service with the same name has the *Running* status.

   If the DxM is not running, try to start the service by right-clicking it and selecting *Start*. If the service immediately stops again, this could be because the configured port is used by another process, or because the installation is corrupt. Check the logging to find out more. If the installation is corrupt, try to install the DxM again manually.

1. Make sure the **UserDefinableApiEndpoint DxM and the manager in SLNet are connected to NATS**.

   To allow communication between the DxM and the manager in SLNet, a connection to the NATS message bus is required.

   - For the DxM, open the [UserDefinableApiEndpoint.txt](#logging) log file and check whether the log line with message "Successfully initialized the MessageBrokerWrapper" is displayed after the most recent startup. There may be errors before this that indicate that the creation of the connection had to be retried. This is fine as long as the success message is logged at the end.

   - For the manager in SLNet, you can check the [SLUserDefinableApiManager.txt](#logging) log file and check for a log line with the exact same message. After that, you should also see a line stating that a subscription was made on a subject ending with "UserDefinableApiTriggerRequest".

   - If both log files are fine, communication should be possible between the DxM and the manager in SLNet. If you do not see the above-mentioned messages in the logging, something could be wrong with the NATS setup. For more information, see [Troubleshooting – NATS](xref:Investigating_NATS_Issues).

1. Make sure the **version of the UserDefinableApiEndpoint DxM is compatible with the DMA**.

   Sometimes, breaking changes need to be made to the communication between the DxM and the DMA. This will result in an increment of the major digit of the DxM version. DxMs with a specific major range version are not compatible with DataMiner versions that are intended to communicate with a different major range version. For example, the 2.X.X range of a DxM is not compatible with DataMiner versions that are made for the 3.X.X range of the DxM.

   To see which range is **supported** by a DataMiner version, check the DxM installer that was delivered with the currently installed DataMiner version. You can find this in the folder `C:\Skyline DataMiner\Tools\ModuleInstallers` on the DMA.

   To see which range is **installed**, go to the "Installed apps" configuration window in Windows and search for the "DataMiner UserDefinableApiEndpoint" app.

   If the installed version range is lower than the supported range, use the installer in the `C:\Skyline DataMiner\Tools\ModuleInstallers` folder to upgrade the DxM. If the installed version range is higher, first uninstall the DataMiner UserDefinableApiEndpoint app via the "Installed apps" window and then re-install it using the installer in that folder.

   Examples:

   | Installed version | Folder version | Action |
   |--|--|--|
   | 3.2.0.14271 | 2.0.2.60564 | Uninstall the current version and reinstall it with the 2.0.2.60564 executable in the "ModuleInstallers" folder. |
   | 2.0.2.60564 | 3.2.0.14271 | Upgrade the current version by running the 3.2.0.14271 executable in the "ModuleInstallers" folder. |
   | 3.2.0.14271 | 3.1.0.13541 | This version should be compatible. Only try downgrading when no other troubleshooting steps resolve the issue. |
   | 3.1.0.13541 | 3.2.0.14271 | This version should be compatible. However, upgrading to the newer version is recommended. |
