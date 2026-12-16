---
uid: Skyline.DataMiner.Net.Apps.DocumentIntelligence
description: "Lists the Document Intelligence helper and related document and error types available through the DataMiner API."
---

# Namespace Skyline.DataMiner.Net.Apps.DocumentIntelligence

[Document Intelligence](xref:docintel) is a DataMiner Intelligence capability that provides an API for analyzing documents. The [DataMiner Assistant module](xref:DataMinerCoreModules#assistant) powers this capability. You can send one or more documents with custom instructions to extract or analyze content using a large language model (LLM).

The main entry point is the [DocumentIntelligenceHelper](xref:DocIntel_DocumentIntelligenceHelper) class, which exposes the `AnalyzeDocuments` method.

## Classes

- [Document](xref:DocIntel_Document): Represents a document to be analyzed.

- [DocumentIntelligenceError](xref:DocIntel_DocumentIntelligenceError): Represents an error returned when document analysis fails.

- [DocumentIntelligenceError.Reason](xref:DocIntel_DocumentIntelligenceError_Reason): Specifies why document analysis failed.

- [DocumentIntelligenceHelper](xref:DocIntel_DocumentIntelligenceHelper): Provides helper methods to analyze documents with the DataMiner Assistant module.
