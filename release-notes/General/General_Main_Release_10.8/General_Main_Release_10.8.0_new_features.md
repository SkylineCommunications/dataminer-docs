---
uid: General_Main_Release_10.8.0_new_features
description: "New features in DataMiner General Main Release 10.8.0, including capabilities and BPA tests planned for this preview release."
---

# General Main Release 10.8.0 – New features - Preview

> [!IMPORTANT]
> We are still working on this release. Some release notes may still be modified or moved to a later release. Check back soon for updates!

## Highlights

*No highlights have been selected yet.*

## New features

#### User-Defined APIs: Triggering APIs in user context [ID 47268]

<!-- MR 10.8.0 - FR 10.7.2 -->

User-defined APIs can now be triggered in the context of an authenticated DataMiner user, in addition to the existing API-token context.

##### Configuration and authorization

API definitions can specify which DataMiner security groups are allowed to trigger the API in user context. A user must belong to at least one allowed group. An empty or missing list does not grant group-based access.

Requests through the API Gateway must carry an active, authenticated SLNet connection ID and a valid gateway authentication signature. Invalid gateway authentication, invalid or inactive connections, unauthenticated connections, and users outside the allowed groups are rejected with an authorization error, without executing the script.

You can also trigger an API from the SLNetClientTest tool or by sending a `TriggerUserDefinableApiRequestMessage` without a token secret. The API will run in the context of the user sending the request, provided that user has access. An administrator connection can trigger any API.

##### Automation script execution

The linked automation script runs using the user's connection, so the user's DataMiner permissions apply. This supports both scripts with an `OnApiTrigger` entry point and script actions without an entry point.

For scripts with an `OnApiTrigger` entry point, the token ID in the trigger context is empty. If a script returns HTTP 401 in user context, the response is treated as invalid Automation output instead of being returned to the API caller.

##### Rate limiting and compatibility

User-context requests do not require an API token and are not subject to token rate limiting. The general API Gateway limit still applies.

User-context triggers are handled only by the local DataMiner Agent, rather than being load-balanced across the cluster.

Existing API-token triggering, token authorization, and token rate limiting remain unchanged. When no user-context connection is supplied, the existing token-based flow is used.
