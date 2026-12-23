---
uid: SLNetClientTest_Inspecting_loaded_services
description: "Use the SLNetClientTest tool to collect the loaded services list and match services by their DMA ID and service ID when troubleshooting."
---

# Inspecting loaded services

Use the *Loaded Services* diagnostic to see which services the connected DataMiner Agent reports as loaded and which DMA hosts each service. The list is a snapshot of what the Agent reports. It does not check the service files on disk.

> [!NOTE]
> This diagnostic only retrieves information. Other options in the SLNetClientTest tool can affect your DataMiner System.

1. [Connect to a DMA using the SLNetClientTest tool](xref:Connecting_to_a_DMA_with_the_SLNetClientTest_tool).

1. Select *Diagnostics* > *DMS* > *Loaded Services*.

1. Select the new *Loaded Services* entry in the message list.

1. Make sure no text filter is applied, then copy the full result to a text file.

   Note which DMA you connected to and when you collected the result.

The result groups services under `AGENT` headings. Each row shows the hosting DMA ID in brackets, followed by the DMA ID and service ID, and then the service name. For example:

```txt
Loaded Services

AGENT 201 = DMA-East (192.0.2.21)
-----
	[201]	201/42	Studio Feed
```

In this example, DMA 201 hosts the service and `201/42` is its DMA ID and service ID. Use `201/42` to match the service to a [Sync Check](xref:Sync_Check) finding, even if the name or hosting DMA has changed. If a service is absent from the list, that does not by itself mean it was deleted or that its files are missing.
