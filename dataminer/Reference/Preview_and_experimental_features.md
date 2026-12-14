---
uid: Preview_and_experimental_features
description: "Learn how preview and experimental features differ in maturity, support, and use, and check what to expect before trying them."
---

# Preview and experimental features

Before a new DataMiner feature becomes generally available, it can first be released as a **preview** feature or as an **experimental** feature. This allows you to try out new functionality early and to give feedback, so that we can take it into account before the feature is finalized.

Not every new feature goes through these stages. Many features are released immediately as generally available features.

The table below summarizes the differences. More details can be found below.

| | Preview | Experimental |
|--|--|--|
| Maturity | Ready for use. Functionality is largely complete. | Early stage. Still subject to major changes. |
| Usage | Use in production is possible, but keep in mind that frequent changes are likely. | Use only on staging or test systems. Breaking changes can occur at any time, without notice.|
| Support | Fully supported. | No support available. |

## Preview features

A preview feature is a feature that is ready for use, but that has not yet reached its final form. Preview features can still change frequently based on feedback and further development.

- **Use**: While it is possible to use preview features in production, keep in mind that these will likely still be subject to frequent changes.

- **Breaking changes**: We aim to avoid breaking changes to preview features. If a breaking change is unavoidable, it is clearly indicated in the release notes.

- **Support**: Preview features are fully supported.

- **Documentation**: In the release notes and in the documentation, preview features are marked with a <span style="display: inline-block; vertical-align: middle; background-color: #d4a017; border: 1px solid #b38600; color: #1a1a1a; padding: 0.1em 0.4em; border-radius: 0.2em; font-size: 0.75em;">Preview</span> label.

> [!NOTE]
> Preview features are subject to frequent changes. Before you upgrade a DataMiner System in which you use a preview feature, always check the release notes for changes to that feature.

## Experimental features

An experimental feature is a feature in an early stage of development. Its functionality, behavior, and configuration can still change considerably, or the feature can be removed altogether.

- **Use**: Only use experimental features on staging or test systems. Do not use them in production.

- **Breaking changes**: Breaking changes to experimental features can be introduced at any time, without notice.

- **Support**: No support is offered for experimental features.

- **Documentation**: Experimental features are only documented in specific cases. Their documentation is not updated until the feature becomes a preview feature or is released as a generally available feature.

> [!WARNING]
> Never use experimental features on a production system. They can cause unexpected behavior, and any configuration you make with them may not be compatible with later DataMiner versions.

## From preview or experimental to generally available

When a feature has reached its final form, the *Preview* or *Experimental* status is removed. This is mentioned in the release notes of the DataMiner version in which this happens. From that moment on, the feature follows the regular support policy and any breaking changes are added to the list of breaking changes.

A feature does not necessarily go through both stages. For example, an experimental feature can become generally available without first being a preview feature.

## Giving feedback

If you would like to submit feedback on a preview or experimental feature, you can use [this feedback form](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=kVYXXxyNMkm3yM6ZCDmsQIL75UzP2YNAmDg89_hi80hURTlZTExXRDREWFM4RTNSTTQ3RU5EVlFCUi4u).

If you encounter bugs or technical problems while working with preview features, please [contact support](xref:Contacting_tech_support).
