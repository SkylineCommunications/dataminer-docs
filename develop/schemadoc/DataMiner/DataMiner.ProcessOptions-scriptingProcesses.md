---
uid: DataMiner.ProcessOptions-scriptingProcesses
---

# scriptingProcesses attribute

Configures the number of SLScripting processes.

## Content Type

| Item | Facet Value | Description |
| --- | --- | --- |
| ***Union*** |  |  |
| &#160;&#160;***string restriction*** |  |  |
| &#160;&#160;&#160;&#160;Enumeration | protocol | Specifies that a separate SLScripting process should be used for every protocol. |
| &#160;&#160;&#160;&#160;Enumeration | [Service] | Specifies that the SLScripting process should be registered as a service. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46869 -->, this option is no longer available: SLScripting always runs as a server. |
| &#160;&#160;***int restriction*** |  |  |

## Parents

[ProcessOptions](xref:DataMiner.ProcessOptions)
