---
uid: LogicQActionsCompilation
description: "Understand when DataMiner compiles C# QActions, where DLLs are stored, how to reference assemblies or other QActions, and which compiler features apply."
---

# QAction Compilation

A QAction gets compiled into a DLL by DataMiner. When exactly a QAction gets compiled by DataMiner depends on whether the [precompile](xref:Protocol.QActions.QAction-options#precompile) option is specified on the QAction:

- If the QAction does not have the [precompile](xref:Protocol.QActions.QAction-options#precompile) option, the QAction is compiled the first time it is triggered.
- If the QAction has the precompile option, it is compiled when an element is created that runs the protocol in which the QAction is defined.

A compiled QAction has the following name: `[protocolName].[protocolVersion].QAction.[QActionID].dll`, e.g., `Microsoft Platform.1.0.0.1.QAction.1.dll`. The QAction DLLs are stored in the directory `C:\Skyline DataMiner\ProtocolScripts`.

DataMiner uses the .NET Compiler Platform (version 2.9) to compile QActions, allowing the use of C# syntax up to and including version 7.3.<!-- RN 23095 -->

DataMiner detects the most recent version of the .NET Framework that is installed and uses this version to compile the QActions against and to execute these in the SLScripting process. The compiled QActions will then target this version of the .NET Framework.

QActions are executed by the SLScripting process, which is 32-bit process.

> [!NOTE]
>
> - If a QAction has no triggers, it should have the precompile option. QActions with the precompile option are compiled in the order in which these appear in the protocol XML. Therefore, if you have a precompile QAction that references another precompile QAction, the referenced precompile QAction should be defined earlier in the protocol XML document.
> - By default, QActions are compiled in Release mode. To let them compile in Debug mode, you can use the [debug](xref:Protocol.QActions.QAction-options#debug) option.

## Referencing assemblies in QActions

A QAction can make use of functionality defined in another DLL. In order to be able to use an external DLL, make sure the DLL is specified in the [dllImport](xref:Protocol.QActions.QAction-dllImport) attribute of the QAction.

```xml
<QAction id="6" name="Process Response" encoding="csharp" triggers="6" dllImport="System.xml.dll">
```

Multiple entries in the `dllImport` attribute need to be separated by a semicolon.

A QAction can also reference another QAction of the connector. When referencing another QAction, use the [ProtocolName] and [ProtocolVersion] placeholders in the [dllImport](xref:Protocol.QActions.QAction-dllImport) attribute. With these placeholders, you can avoid having to update the references every time the protocol name or version is updated.

```xml
<QAction id="6" name="Process Response" encoding="csharp" triggers="6" dllImport="System.xml.dll;[ProtocolName].[ProtocolVersion].QAction.1.dll">
```

Referencing another QAction is mainly done in case the referenced QAction contains generic code. This allows you to centralize code in one QAction that is then used by other QActions that make use of the functionality defined in this generic QAction. This is a recommended practice as it helps avoid code duplication.

> [!NOTE]
> The generic QAction typically will not be triggered by any parameters (i.e., no *triggers* attribute is present for the QAction containing the generic code), and the QAction does not have an entry point method.

The QAction that is referred to by another QAction must be compiled before the referring QAction is compiled. Therefore, QActions that are referred to by other QActions must use the [precompile](xref:Protocol.QActions.QAction-options#precompile) option.

The following code fragment shows an example of a generic QAction that is used by another QAction. The generic QAction defines a data model class "Probe", which can then be used in the other QAction.

```xml
<QAction id="1" name="Generic Functionality" encoding="csharp" options="precompile">
<![CDATA[
namespace Skyline.Protocol.Model
{
    public class Probe
    {
        public Probe(string name, int state, double capacity)
        {
            Name = name;
            State = state;
            Capacity = capacity;
        }

        public string Name { get; set; }

        public int State { get; set; }

        public double Capacity { get; set; }

        // ...
    }
}
]]>
</QAction>
```

```xml
<QAction id="7" name="Process Table Content" encoding="csharp" triggers="7" dllImport="[ProtocolName].[ProtocolVersion].QAction.1.dll">
<![CDATA[
using Skyline.DataMiner.Scripting;
using Skyline.Protocol.Model;

public static class QAction
{
    public static void Run(SLProtocol protocol)
    {
        Probe probe = new Probe("Probe 1", 0, 1000);

        // ...
    }
}
]]>
</QAction>
```

There is an important difference between QAction DLLs and third-party DLLs. When a protocol is updated, the QActions are recompiled and the new versions of these QActions are loaded in the application domain. The protocol will then start using these new versions of the QActions. This allows the editing of QActions of protocols without needing a restart of the SLScripting process (which requires a DataMiner restart). Restarting the elements that run the protocol suffices to start using the edited QAction.

This is not the case for third-party DLLs, unless the assembly version of the third-party changed.
Once a specific version of an assembly was loaded in the application domain, these cannot be unloaded, so a DataMiner restart is required in order to start using an edited third-party DLL that has the same assembly version.

![QAction DLLs](~/develop/images/QAction_loading_in_SLScripting.svg)

> [!NOTE]
> When developing connectors in a Visual Studio solution (typically using [DIS](xref:Developing_connectors_as_Visual_Studio_solutions)), you do not need to manually specify the `dllImport` attribute.
Instead, if you want to reference another QAction, add a project reference to the other QAction project. If you want to reference an external DLL, add the DLL to the Dlls folder of the solution and an assembly reference to that assembly. Alternatively, add a NuGet package reference to the QAction project.
> You also do not need to explicitly specify the `precompile` option or put the QAction XML elements in the correct order: When DIS or the CI/CD pipeline constructs the assembled protoccl XML from the connector solution, it will automatically put the QActions in the correct order, add the `precompile` option where needed and populate the `dllImport` attribute.

## Using native DLLs in QActions

The previous section explained how you can use managed assemblies in a QAction. It is also possible to use unmanaged, or native, DLLs in a QAction.

### Deploying native DLLs on a DataMiner Agent

> [!IMPORTANT]
>
> Never put native DLLs in `C:\Skyline DataMiner\Files` or a subfolder thereof. Although putting these there would result in the DLLs to be found by the SLScripting process, this directory is intended to contain solely the DataMiner assemblies, not assemblies used by e.g. connectors.
Also, DLLs in this directory are not synchronized across Agents in the System. Instead, the DLLs should end up in a (subfolder) of the `C:\Skyline DataMiner\ProtocolScripts\DllImport` folder as this folder does get synchronized across the System.

When developing a connector in a connector solution, you can put the native DLL in the `Dlls` folder (or a subfolder thereof if you need to ensure that the native dlls must be put in a version-specific destination folder). These Dlls then are put in the `C:\Skyline DataMiner\ProtocolScripts\DllImport` directory (or a subfolder thereof if you used a subfolder in the `Dlls` folder).

> [!NOTE]
> DIS currently only processes DLLs in the `lib` folder of a NuGet package. Native DLLs stored elsewhere in the package, for example in the `runtimes` folder, are not processed automatically. Extract these files from the package and add them to the `Dlls` folder of the connector solution. When extracting native DLLs from the package, make sure to extract the correct ones that match the architecture (e.g. win-x86).

### Loading native DLLs from a QAction

#### Using a vendor-supported native library path

If the vendor of the native library or its managed wrapper provides a documented setting for specifying the native library directory, use that setting.
Such a setting can, for example, be exposed through an initialization method, configuration property, or environment variable.

For example, to load the native `librdkafka.dll` from the managed [Confluent.Kafka](https://www.nuget.org/packages/Confluent.Kafka/) wrapper, you can use the [Load](https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.Kafka.Library.html#Confluent_Kafka_Library_Load_System_String_) method.

A vendor-supported mechanism is preferred because the vendor can ensure that:

- The correct top-level native DLL is loaded.
- Indirect native dependencies are located.
- The appropriate library version and processor architecture are selected.
- Native library handles remain loaded for as long as they are needed.

Consult the vendor documentation to determine whether such a setting is available and whether it also applies to the dependencies of the native DLL.

#### Specifying a path with DllImportAttribute

[Platform Invoke (P/Invoke)](https://learn.microsoft.com/dotnet/standard/native-interop/pinvoke) allows managed code to call functions implemented in an unmanaged DLL. The [`DllImportAttribute`](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.dllimportattribute?view=netframework-4.8.1) identifies the native DLL and the function to invoke. The DLL name can be specified as an absolute path:

```csharp
[DllImport(@"C:\Skyline DataMiner\ProtocolScripts\DllImport\mynativelib\1.0.1\mynativeassembly.dll", CallingConvention = CallingConvention.Cdecl)]
private static extern int Initialize();
```

An absolute path ensures that the specified top-level DLL is loaded from that location. This allows to specify the path where the native DLL was deployed. Note that the path must be a compile-time constant and cannot be selected from the connector configuration at runtime. Environment variables are not automatically expanded either.

#### Other native DLL loading options

If a vendor-supported setting or `DllImportAttribute` is not suitable, alternatives include:

- Loading the DLL explicitly with [`LoadLibraryEx`](https://learn.microsoft.com/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryexw).
- Registering process-wide search directories with [`SetDefaultDllDirectories`](https://learn.microsoft.com/windows/win32/api/libloaderapi/nf-libloaderapi-setdefaultdlldirectories) and [`AddDllDirectory`](https://learn.microsoft.com/windows/win32/api/libloaderapi/nf-libloaderapi-adddlldirectory).
- Using the legacy [`SetDllDirectory`](https://learn.microsoft.com/windows/win32/api/winbase/nf-winbase-setdlldirectoryw) function.
- Adding the directory to the process-level `PATH` environment variable.

These alternatives can affect the entire SLScripting process. For more information, see [Dynamic-Link Library Security](https://learn.microsoft.com/windows/win32/dlls/dynamic-link-library-security).

### Isolating conflicting native library versions

Note that different connectors can execute QActions in the same SLScripting process. If different connectors use native DLLs with the same name but require different versions, Windows could reuse the version that is already loaded in the process.

If a connector must use a specific native DLL version without being affected by other connectors, make sure the native DLLs are deployed in a version-specific folder (see [Deploying native DLLs on a DataMiner Agent](#deploying-native-dlls-on-a-dataminer-agent)), and configure the protocol to run in its own SLScripting process using [`RunInSeparateInstance`](xref:Protocol.SystemOptions.RunInSeparateInstance). From DataMiner 10.5.4/10.6.0 onwards, an individual element can instead be configured to [run in isolation mode](xref:Adding_elements#adding-elements-in-isolation-mode).

## Preprocessor directives

During QAction compilation, DataMiner automatically adds the following preprocessor directives:

- **DCFv1**: <!-- RN 10061 --> Indicates that this DataMiner version supports DCFv1.
- **DBInfo**: <!-- RN 10395 --> The presence of this directive indicates that the [GetLocalDatabaseType](xref:Skyline.DataMiner.Scripting.SLProtocol.GetLocalDatabaseType) method can be used to get the type of the local database.
- **ALARM_SQUASHING**:<!-- RN 29549 --> Indicates that this DataMiner version supports alarm squashing code.

These preprocessor directives were introduced together with the corresponding feature. This allowed connector developers to conditionally include functionality in a connector depending on whether the DataMiner Agent on which the QAction was compiled against supported the feature (i.e. defined the preprocessor directive).

For example, it was good practice to use "#if DBInfo" in order to check whether the method was supported on the DataMiner Agent.

  ```csharp
  #if DBInfo
  string databaseType = protocol.GetLocalDatabaseType();
  protocol.Log($"QA{protocol.QActionID}|Run|Local DB type is: {databaseType}", LogType.Information, LogLevel.NoLogging);
  #else
  protocol.Log($"QA{protocol.QActionID}|Run|This version cannot check local DB.", LogType.Information, LogLevel.NoLogging);
  #endif
  ```

However, since the minimum supported DataMiner version now already supports all these features, checking for the availability of the feature (e.g. via `#if DBInfo`) as illustrated above is no longer required.
