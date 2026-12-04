---
uid: SLLogCollector
description: "Use the SLLogCollector tool to easily collect log information and memory dumps from a DataMiner Agent to troubleshoot DataMiner issues."
---

# SLLogCollector

## About SLLogCollector

SLLogCollector is a tool that can be used to easily collect log information and memory dumps from a DataMiner Agent. Log collection can be very useful to troubleshoot issues in DataMiner.

From DataMiner 10.5.0 [CU16]/10.6.0 [CU4]/10.6.7 onwards<!--RN 45435-->, SLLogCollector also collects the system environment variables. These are stored in the log package in the file `Windows\SystemEnvironmentVariables.txt`.

> [!NOTE]
>
> - This tool requires .Net Framework 4.8 or higher.<!-- RN 38966 -->
> - If our DataMiner Support team has requested that you run this tool, they will also provide a link to a secure SharePoint site where you can upload the resulting package.
> - From DataMiner 10.3.0 [CU20]/10.4.0 [CU8]/10.4.11 onwards<!--RN 40815-->, you can no longer use the built-in Windows file archiver to open and extract the SLLogCollector archives. Use a third-party tool such as [7-Zip](https://www.7-zip.org/) instead.

## Accessing SLLogCollector

This log collector tool is available on every DMA in the folder `C:\Skyline DataMiner\Tools\SLLogCollector`.

You can also access SLLogCollector from the shortcut menu of the [DataMiner Taskbar Utility](xref:DataMiner_Taskbar_Utility). To do so, right-click the taskbar utility icon and select *Launch* > *Tools* > *Log Collector*.

If SLLogCollector is not installed on your DataMiner Agent, you can download it from [DataMiner Dojo](https://community.dataminer.services/download/sllogcollector/).

## Running SLLogCollector

To use the SLLogCollector tool:

1. In the folder mentioned above, double-click `SL_LogCollector.exe`.

1. Optionally, create a CollectorConfig XML file to fine-tune which resources are collected. See [Using a custom CollectorConfig XML file](#using-a-custom-collectorconfig-xml-file).

1. Configure the necessary options:

   - From DataMiner 10.4.0 [CU21]/10.5.0 [CU9]/10.5.12 onwards<!-- RN 43588 -->, if you do not want to execute the BPA tests available in the system, clear the *Run BPAs* checkbox.

     If this checkbox is selected, or in earlier DataMiner versions starting from DataMiner 10.3.3/10.4.0<!-- RN 35436 -->, each time the *SLLogCollector* tool is run, it will order the [*Standalone BPA Executor* tool](xref:Standalone_BPA_Executor) to execute BPA tests:

     - From DataMiner 10.6.6/10.7.0 onwards<!--RN 45228-->, only the BPA tests deployed by default are rerun when a log package is created.

     - Prior to DataMiner 10.6.6/10.7.0, all BPA tests available in the system are rerun.

     The files containing the test results will have names using the `<BPA Name>_<Date(yyyy-MM-dd_HH)>` format and can be found in the `C:\Skyline DataMiner\Logging\WatchDog\Reports\Pending Reports` folder.

     > [!NOTE]
     >
     > - From DataMiner 10.6.6/10.7.0 onwards<!-- RN 45053 -->, if it is not possible to execute the BPA tests, SLLogCollector will skip their execution and instead collect the results of their last successful run.
     > - All BPA test results available on the system are included in the log package, including results from non-default BPA tests, even if these tests are no longer rerun when a package is created.

   - To only collect logging for the period since DataMiner was last started, select *Exclude logging of previous run of DataMiner*.

   - From DataMiner 10.6.9/10.7.0 onwards<!--RN 45722-->, you can select *Output pending calls* to include pending calls in the generated package. By default, pending calls are collected for all elements with runtime errors. If you want to include additional elements, do the following:

     1. Select *Load elements*.

     1. Connect to DataMiner using Windows credentials or manual login.

        When the connection has been established, a list of all elements in the system is displayed.

     1. Select the elements for which pending calls should be collected.

        Elements with runtime errors are automatically selected.

     > [!NOTE]
     >
     > - The *Output pending calls* option is automatically enabled when any running processes have runtime errors linked to elements.
     > - Prior to DataMiner 10.6.9/10.7.0, the *Output pending calls* option is not available, but pending calls are automatically included in the generated package for elements with runtime errors.

   - From DataMiner 10.6.7/10.7.0 onwards<!--RN 45044-->, you can select *Collect DLL info* to include information about DLL files in the generated package. If this option is enabled, the package will contain the following details for all DLL files found in the `C:\Skyline DataMiner\Files` and `C:\Skyline DataMiner\ProtocolScripts` folders:

     - Name
     - Version
     - Culture
     - Public key
     - Dependencies

   - To collect memory dumps as well as logging, select *Include memory dump*. Then select for which process(es) memory dumps should be collected and when these should be collected.

     To capture a memory dump immediately and another if a selected process encounters an unhandled exception, under *When to create memory dump*, select *Now and when process encounters an unhandled exception*. Collection starts when you click *Start*.

     Ending a process in Task Manager does not trigger an unhandled exception and is therefore not a valid test of this option.

     ![SLLogCollector with the unhandled-exception memory dump option selected](~/dataminer/images/SLLogCollector_UnhandledException.png)
     
     > [!NOTE]
     > When you select the option to collect memory dumps and one or more runtime errors are present, processes affected by these runtime errors are automatically selected.

   - From DataMiner 10.6.3/10.7.0 onwards<!-- RN 44384 -->, to collect logs from one or more other DataMiner Agents or to upload the package to the cloud, use the *Trigger remote LogCollector* and *Offload packages to cloud* options. See [Remote log collection](#remote-log-collection).

   - Use the radio buttons to select the location where the log package will be saved. By default, logs are saved to `%USERPROFILE%\Desktop\SL_LogCollector`.

1. When the configuration is complete, click *Start*.

   > [!NOTE]
   > If you just want to use the default settings and save the package to your desktop, there is no need to configure any of the options mentioned in the previous step. All you need to do is click the *Start* button. In case of RTEs, memory dumps are included automatically.
   >
   > ![SLLogCollector](~/dataminer/images/SLLogCollector.png)<br>*SLLogCollector in DataMiner 10.6.7*

1. To view information on the actions of the tool, expand the *Console* section at the bottom of the window. For more detailed information, click the *Show detailed log* button.

## Running SLLogCollector via command line

You can also run the tool via command line, using the options listed below.

| Option | Description |
|--------| ----------- |
| `-c`<br>`--console` | Runs the console version of the tool. Always specify this option if you want to run the tool via command line. |
| `-h`<br>`-?`<br>`--help` | Shows help. |
| `-f=VALUE`<br>`--folder=VALUE` | Determines the folder where the logging should be saved. Default: `C:\Skyline_Data\` |
| `-d=VALUE`<br>`--dumps=VALUE` | Allows you to specify the process names or IDs for which dumps should be taken. "VALUE" should be a comma-separated list of names or IDs. |
| `-m=VALUE`<br>`--memory=VALUE` | If this option is added, an additional dump will be taken after the process reaches the amount of memory (in MB) specified as "VALUE". |
| `-b=VALUE`<br>`--bpas=VALUE` | If "VALUE" is set to true (default), BPA tests are executed before log collection. If set to false, they are not executed. Available from DataMiner 10.4.0 [CU21]/10.5.0 [CU9]/10.5.12 onwards.<!-- RN 43588 -->|
| `--dll=VALUE` | If "VALUE" is set to true, DLL info is collected. Available from DataMiner 10.6.7/10.7.0 onwards.<!-- RN 45044 -->|
| `-a=VALUE`<br>`--agents=VALUE` | Comma-separated list of Agent names to remotely collect logs from. Available from DataMiner 10.6.3/10.7.0 onwards. Requires SupportAssistant 1.8.0.0 or higher.<!-- RN 44384 -->|
| `-o=VALUE`<br>`--offload=VALUE` | If "VALUE" is set to true, logs are offloaded to the cloud. Available from DataMiner 10.6.3/10.7.0 onwards. Requires SupportAssistant 1.8.0.0 or higher.<!-- RN 44384 -->|

For example:

```txt
SL_LogCollector.exe -c -d=25784,2319
SL_LogCollector.exe -c -h
```

> [!NOTE]
> By default (from DataMiner 10.3.3/10.4.0 onwards<!-- RN 35436 -->), each time the *SLLogCollector* tool is run, it will order the [*Standalone BPA Executor* tool](xref:Standalone_BPA_Executor) to execute BPA tests:
>
> - From DataMiner 10.6.6/10.7.0 onwards<!--RN 45228-->, only the BPA tests deployed by default are rerun when a log package is created.
> - Prior to DataMiner 10.6.6/10.7.0, all BPA tests available in the system are rerun.
>
> The files containing the test results will have names using the `<BPA Name>_<Date(yyyy-MM-dd_HH)>` format and can be found in the `C:\Skyline DataMiner\Logging\WatchDog\Reports\Pending Reports` folder.
>
> From DataMiner 10.4.0 [CU21]/10.5.0 [CU9]/10.5.12 onwards<!-- RN 43588 -->, an option is available that makes it possible to skip these BPA tests (see table above).

## Remote log collection

From DataMiner 10.6.3/10.7.0 onwards<!-- RN 44384 -->, SLLogCollector can collect logs from other DataMiner Agents in the cluster and optionally upload the resulting packages to the cloud. This requires SupportAssistant 1.8.0.0 or higher.

- Select *Trigger remote LogCollector* to remotely collect logs from one or more other DataMiner Agents. A list with checkboxes is displayed where you can select the Agents on which LogCollector should run. The collected packages are placed at the selected location (the default folder or a custom folder).

  > [!NOTE]
  >
  > - On single-Agent systems, *Trigger remote LogCollector* is disabled, as there are no other Agents to remotely collect logs from.
  > - The local Agent is always selected in the Agent list and cannot be cleared.
  > - When *Trigger remote LogCollector* is enabled and memory dumps are included, the dumps can only be collected immediately. The option to determine when the dumps are collected is then disabled.
  > - When memory dumps are included and more than half of the detected Agents are selected, a warning is displayed, as creating dumps on many Agents at the same time can affect the performance of your DMS.

- Select *Offload packages to cloud* to upload the resulting log packages to the cloud. This also triggers the remote LogCollector, so you can select the Agents on which LogCollector should run in the same way. After you click *Start*, a GUID will be displayed, which you can provide to Skyline via an existing support email thread so the package can be fetched.

  > [!NOTE]
  > When *Offload packages to cloud* is enabled, *Trigger remote LogCollector* is always enabled as well, including on single-Agent systems, because the offload uses the same flow behind the scenes.

Both options are only available when all detected DataMiner Agents are [connected to dataminer.services](xref:Connecting_your_DataMiner_System_to_the_cloud). If at least one Agent is not connected to dataminer.services, remote log collection and offload to the cloud are unavailable and a warning is displayed. In that case, if no other Agents can be detected, the *Trigger remote LogCollector* and *Offload packages to cloud* options are not shown.

## Using a custom CollectorConfig XML file

You can use a custom CollectorConfig XML file to indicate which resources need to be collected. This file should be placed in the folder `C:\Skyline DataMiner\Tools\SLLogCollector\LogConfigs`. By default, this folder will contain a *Default.xml* file, listing a default list of resources to be collected.

> [!NOTE]
> From DataMiner 10.2.0 [CU11]/10.3.2 onwards, instead of in the default folder `C:\Skyline DataMiner\Tools\SLLogCollector\LogConfigs`, you can place the custom CollectorConfig XML file in a `LogConfig` folder within the same folder as `SL_LogCollector.exe`. <!-- RN 34739 -->

To customize the collected resources, add your own custom XML file to this folder, specifying the "collectors" that should be used.

Here is an example of such a configuration file:

```xml
<ResourceCollectorConfig>
   <Collectors>
      <File name="Collector1">
         <Source>C:\Windows\System32\LogFiles\Apache</Source> <!--Search in this folder-->
         <Destination>Cassandra\Apache</Destination> <!--Place the results here-->
        <Patterns>
           <Pattern amount="1">cassandra-stderr*</Pattern> <!--take the most recent cassandra-stderr*-->
           <Pattern amount="1">cassandra-stdout*</Pattern> <!--take the most recent cassandra-stdout*-->
           <Pattern amount="1">commons-daemon*</Pattern><!--take the most recent cassandra-daemon*-->
        </Patterns>
      </File>
      <Http name="Collector2">
         <Source>http://127.0.0.1:8222</Source> <!--The host info-->
         <Destination>NATS\APICalls</Destination> <!--Relative path to save the result file-->
         <Endpoints>
            <Endpoint name="connz"> <!--An endpoint named connz that will be contacted-->
               <Requests>
                  <Request>subs=detail&amp;sort=bytes_to&amp;auth=1</Request><!--a query to send to connz-->
               </Requests>
            </Endpoint>
            <Endpoint name="routez"> <!--An endpoint named routez that will be contacted-->
               <Requests>
                  <Request></Request> <!--empty request-->
               </Requests>
            </Endpoint>
         </Endpoints>
      </Http>
      <Exe name="Collector3">
         <Source>C:\Program files\Cassandra\Bin</Source> <!--The location of the executable-->
         <Executable>nodetool.bat</Executable> <!--The executable-->
         <Destination>Nodetool</Destination> <!--The relative path to save the result-->
         <Commands>
            <Command>status</Command> <!--A command called status to be passed to the executable-->
            <Command>cfstats</Command> <!--A command called cfstats to be passed to the executable-->
         </Commands>
      </Exe>
   </Collectors>
</ResourceCollectorConfig>
```

In this example, three collectors have been defined, each of a different type:

- Collector1 is a collector of [type "File"](#collectors-of-type-file) and will order SLLogCollector to **retrieve a set of files** (e.g., log files).

- Collector2 is a collector of [type "Http"](#collectors-of-type-http) and will order SLLogCollector to **send an HTTP request** to a server and to store the response.

- Collector3 is a collector of [type "Exe"](#collectors-of-type-exe) and will order SLLogCollector to **run an executable file** and to store the output.

### Collectors of type File

Collectors of type "File" can be used to retrieve files matching a specific pattern. You can configure them using the following XML elements and attributes:

| Element/attribute | Type | Mandatory | Description |
|-------------------|------|-----------|-------------|
| File@name         | String | Yes | The name for the collector. |
| File.Source       |  | Yes | The folder in which SLLogCollector will search for files and folders. |
| File.Destination  |  | Yes | The (relative) path to the destination folder in the archive. |
| File.Patterns     |  | Yes | The element containing all search patterns. |
| File.Patterns.Pattern |  | Yes | A [Microsoft .Net search pattern](https://docs.microsoft.com/en-us/dotnet/api/system.io.directory.enumeratefiles?view=net-5.0#System_IO_Directory_EnumerateFiles_System_String_System_String_) to filter file names or file paths. |
| File.Patterns.Pattern@amount | Int | No | The X most recent items to be copied. |
| File.Patterns.Pattern@recursive | Bool | No | Whether to search recursively or not. Default: false. |
| File.Patterns.Pattern@isFolder | Bool | No | If true, SLLogCollector will search for folders matching the pattern and will copy the entire content of the matching folders. Default: false. |

### Collectors of type Http

Collectors of type "Http" can be used to send an HTTP request to a server and store the response. You can configure them using the following XML elements and attributes:

| Element/attribute | Type | Mandatory | Description |
|-------------------|------|-----------|-------------|
| Http@name | String | Yes | The name for the collector. |
| Http.Source |  | Yes | The IP address and port to which the requests have to be sent. Format: `http://ip:port` |
| Http.Destination |  | Yes | The (relative) path to the destination folder in the archive. |
| Http.Endpoints |  | Yes | The element containing all endpoints. |
| Http.Endpoints.Endpoint |  | Yes | The element grouping all information on a particular endpoint. |
| Http.Endpoints.Endpoint@name | String | Yes | The name of the endpoint. |
| Http.Endpoints.Endpoint.Requests |  | Yes | The element containing all requests to be sent to the endpoint. |
| Http.Endpoints.Endpoint.Requests.Request |  | Yes | The request to be sent. |
| Http.Endpoints.Endpoint.Requests.Request.fileName | String | No | The name of the file in which the response has to be saved. Default: `<Endpoint.name> <Endpoint.Requests.Request>.txt` |

### Collectors of type Exe

Collectors of type "Exe" can be used to run an executable file and store the output. You can configure them using the following XML elements and attributes:

| Element/attribute | Type | Mandatory | Description |
|-------------------|------|-----------|-------------|
| Exe@name | String | Yes | The name for the collector. |
| Exe.Source |  | Yes | The folder in which the executable is located. |
| Exe.Executable |  | Yes | The name of the executable. |
| Exe.Destination |  | Yes | The (relative) path to the destination folder in the archive. |
| Exe.Commands |  | Yes | The element containing all commands to be run. |
| Exe.Commands.Command |  | Yes | The command to be run. |
| Exe.Commands.Command@fileName | String | No | The name of the file in which the result has to be saved. Default: `<executable> <command>.txt` |

## Troubleshooting

In some cases, SLLogCollector can seem to get stuck when collecting files. This usually has one of the root causes detailed below.

Additionally, each SLLogCollector instance writes its own [internal log file](#sllogcollector-logs), which can help diagnose issues.

### SLLogCollector logs

Each SLLogCollector instance writes its own internal log file named `log-[creation timestamp].txt`. These log files are stored in `C:\ProgramData\Skyline Communications\SLLogCollector`.

> [!NOTE]
> Prior to DataMiner 10.5.0 [CU19]/10.6.0 [CU7]/10.6.4<!--RN 44668-->, all logging is stored in two files: `SL_LogCollector_fulllog.log` and `SL_LogCollector_Log.log`, located in `C:\ProgramData\Skyline\DataMiner\SL_LogCollector`.

### Nodetool missing JAVA_HOME

**Issue**: When nodetool cannot resolve a *JAVA_HOME* variable (either in the session or system-wide), it goes into an error mode without exiting, which can block SLLogCollector.

**Symptoms**: In the *Details* window of the Windows Task Manager, there is a *cmd.exe* entry with the following string in the *Command line* column: `C:\WINDOWS\system32\cmd.exe /c ""C:\Program Files\Cassandra\bin\nodetool.bat" status"`

**Workaround**: Either define *JAVA_HOME* in the environment variables of the PC, or replace `if NOT DEFINED JAVA_HOME goto :err` with `if NOT DEFINED JAVA_HOME set JAVA_HOME=C:\Program Files\Cassandra\Java` in *nodetool.bat*.

**Solution**: Install DataMiner 10.3.0 [CU15], 10.4.0 [CU3], 10.4.6, or higher.<!-- RN 39409 -->

### Large number of files

**Issue**: When certain folders, e.g., the SRM debug location or the Logging\FormatterExceptions folder, contain a large number of files, it can take a long time before SLLogCollector has managed to copy these over.

**Symptoms**: One core of the CPU shows high usage. Under `C:\ProgramData\Skyline\DataMiner\SL_LogCollector\Temp_<guid>`, Files are slowly being added to the `\Logs\Skyline DataMiner\Logging\FormatterExceptions` or `\Logs\Skyline DataMiner\SRM...` folder.

**Workaround**: Manually clean up folders that contain an excessive number of files.

<!-- **Solution**: TBD - RN 39894 -->

### HTTP request timeouts

**Issue**: In case of a large database cluster (usually OpenSearch or Elasticsearch), SLLogCollector takes a long time to cycle through every combination of IP/Request/Endpoint. Each of these can take up to 5 minutes.

**Symptoms**: After you have waited 5 minutes, the SLLogCollector logging shows warnings containing URLs.

**Workaround**: Remove the corresponding HTTP collector from the SLLogCollector default config:

1. Open the file `C:\Skyline DataMiner\Tools\SLLogCollector\LogConfigs\default.xml` in a code editor (e.g., Notepad++).

1. Search for the `<Http name="ElasticApi">` tag.

1. Remove the content starting from that tag up to and including the closing `<\Http>` tag.

1. Save the file and restart SLLogCollector.

<!-- **Solution**: TBD - task 241544 -->

### Other issues

If SLLogCollector seems stuck, but none of the issues mentioned above apply for your situation, follow the steps below to gather information so we can investigate the issue:

1. Open a command prompt as administrator.

1. Enter the following command to navigate to the Procdump folder: `cd C:\Skyline DataMiner\Tools\Procdump`.

1. Enter the following command to create a dump file: `procdump -ma <PID of SL_LogCollector>`.

   In the command above, replace `<PID of SL_LogCollector>` with the PID indicated in the *PID* column for *SL_LogCollector* in the *Details* tab of the Windows Task Manager.

   The resulting file will be placed in the folder `C:\Skyline DataMiner\Tools\Procdump\`.

1. Send the resulting .dmp file to <support@dataminer.services>.
