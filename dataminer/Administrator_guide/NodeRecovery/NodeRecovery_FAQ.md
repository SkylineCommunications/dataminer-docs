---
uid: NodeRecovery_FAQ
description: "Learn how Node Recovery answers common cluster outage questions and guides setup, network splits, and monitoring checks."
---

# Frequently asked questions about Node Recovery

## Can I mark a node as being in maintenance?

Yes. See [Maintenance mode](xref:NodeRecovery_States#maintenance-mode) for more information.

## Can Node Recovery detect DataMiner itself going down?

Not yet. Node Recovery's [outage detection](xref:NodeRecovery_Detection) currently only supports outages where machines cannot reach each other over the network. These scenarios include power or network cuts, but do not cover scenarios where the server is still running but DataMiner is unable to start or is no longer running correctly.

## How does Node Recovery handle manual shutdowns compared to crashes?

When Node Recovery detects a clean shutdown request, such as a manual restart of Windows or the NodeRecovery Windows service, it assumes the node will return shortly. Observing nodes mark it as *Unknown* in their local view and wait for a heartbeat until `FirstHeartbeatThresholdMilliseconds` is exceeded. In contrast, an unexpected NodeRecovery process or system crash or a node disappearing without a clean shutdown notification is detected using `OutageThresholdMilliseconds` for a previously healthy node. Depending on the configured thresholds, this means an outage after a clean shutdown can be detected much later.

For more information, see [Manual shutdowns and unexpected outages](xref:NodeRecovery_Detection#manual-shutdowns-and-unexpected-outages).

## How does NodeRecovery deal with network splits?

Only the part of the cluster that has more than half of the total nodes will be able to detect outages using the global detection mechanism. See [Network splits](xref:NodeRecovery_Detection#network-splits) for more information.

## Why does a single node not trigger global recovery when the other two nodes are unreachable?

In a three-node cluster, a single node cannot form the majority required for global outage detection. It cannot distinguish an outage of the other nodes from a network split, where those nodes might still be running. See [Network splits](xref:NodeRecovery_Detection#network-splits) for an illustrated example and information about manual intervention.

## What technology does Node Recovery use behind the scenes?

- Heartbeats are sent over the NATS communication bus.
- Scripts are launched through an SLNet connection to the local (healthy) Agent.
- The Raft leader election algorithm is used to determine which Agent triggers [global state change scripts](xref:NodeRecovery_Triggers#global-state-change).

> [!TIP]
> For more information, refer to [In Search of an Understandable Consensus Algorithm](https://classpages.cselabs.umn.edu/Spring-2018/csci8980/Papers/Consensus/Raft.pdf)

## What happens if Node Recovery is installed on a DataMiner Agent where Swarming is not enabled?

The *NodeRecovery* service will start up but will not send out heartbeats or perform outage detection. It will also not trigger any scripts. Once swarming is enabled, Node Recovery will automatically start functioning without requiring a restart of the service.

## Are any actions required after adding a new node to the cluster or removing a node from the cluster?

After adding a new node to the cluster or removing a node from the cluster, no actions are required.

If a node is added, Node Recovery will automatically discover the new node through SLNet and start monitoring it.

If a node is removed, NodeRecovery will automatically detect that the node is no longer present through SLNet and will stop monitoring it.

## Where can I find the NodeRecovery log files?

See [Node Recovery troubleshooting](xref:NodeRecovery_Troubleshooting).

## How many DataMiner Agents are required to use Node Recovery?

NodeRecovery requires a cluster of at least two DataMiner Agents to monitor each other for outages and launch local state change scripts. However, global state change detection requires at least three DataMiner Agents.

## Is a change log available for Node Recovery?

Yes. See [Node Recovery change log](xref:NodeRecovery_change_log) for a detailed list of changes per version.

## Are any other resources available to get me started?

Yes, in the [DataMiner Catalog](https://catalog.dataminer.services), you should find at least these two items when searching for "Node Recovery":

- [Node Recovery Playground](https://catalog.dataminer.services/details/466a5174-e890-4a9d-9ee7-cc4ac7841e58)
- [Node Recovery - Rebalance across healthy Agents](https://catalog.dataminer.services/details/3de8405e-7156-4a0a-b8c5-80937de0f4ed)

