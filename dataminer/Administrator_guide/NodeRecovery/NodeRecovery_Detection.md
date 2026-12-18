---
uid: NodeRecovery_Detection
description: "Learn how NodeRecovery detects full server outages, local and global cluster states, and network splits to trigger scripts and protect cluster resilience."
---

# Outage detection

On every node in the DataMiner cluster, a DataMiner NodeRecovery module keeps an eye on the other nodes. It does this by exchanging heartbeats over the NATS communication bus. If a node has not seen heartbeats from a certain node for a period of time, that observing node will mark the other node as being in outage.

Different [node states](xref:NodeRecovery_States) are possible based on this: *Healthy*, *Outage*, or *Unknown*.

Any detected state changes can trigger [outage scripts](xref:NodeRecovery_Triggers). These can perform actions such as rebalancing of functionality to healthy nodes. If multiple state changes are detected at the same time, a trigger script is only executed once.

The intervals at which heartbeats get sent out and outage detection times can be configured in the [Node Recovery settings](xref:NodeRecovery_Settings).

## Supported outage types

At present, DataMiner Node Recovery can detect **full server outages**, where machines cannot reach each other over the network. These scenarios include power or network cuts.

In its current version, NodeRecovery will **not** detect scenarios where a server is still running but the DataMiner software is not running, blocked, or unable to start up.

## Manual shutdowns and unexpected outages

When Node Recovery detects a clean shutdown request, such as a manual restart of Windows or the NodeRecovery Windows service, it assumes that the node will return shortly. Observing nodes then mark the node as *Unknown* in their local view and wait for its first heartbeat after the restart. If no heartbeat is received within the configured [FirstHeartbeatThresholdMilliseconds](xref:NodeRecovery_Settings#outage-settings), they mark the node as *Outage*.

In contrast, an unexpected NodeRecovery process or system crash or a node disappearing without a clean shutdown notification is detected through missing heartbeats. A node that was *Healthy* is marked as *Outage* in the local view when [OutageThresholdMilliseconds](xref:NodeRecovery_Settings#outage-settings) is exceeded. Depending on the configured thresholds, an outage following a clean shutdown can therefore be detected much later than an unexpected outage.

## Local vs. global detection

### Local detection

Every node managed by Node Recovery maintains a local view of the cluster from its own viewpoint. This means that multiple nodes can see a different state, for example, when a link is down between two specific nodes but not from those nodes to other nodes.

Whenever the local state changes, [a script can be triggered](xref:NodeRecovery_Triggers). Keep in mind that this will trigger the script on any node that has observed a change in its local view.

### Global detection

Node Recovery also maintains a global cluster view. In this view, a consensus is made about which nodes are in outage based on the local views from all nodes in the cluster.

Global outage detection requires a cluster of at least three nodes. This minimum prevents a network split from causing both sides of a two-node cluster to incorrectly consider themselves the valid cluster majority. For more information, refer to [Network splits](#network-splits).

The global state is calculated and maintained by an elected leader node. When a leader node goes down, a new leader is elected automatically, provided the majority of the nodes are still available. If there is no cluster majority, no global state changes will be detected until the cluster majority is restored.

The leader node aggregates local state views from all nodes in the cluster and determines the global consensus state. For detailed information on how the global state is calculated from local view states, refer to [Global state calculation](xref:NodeRecovery_States#global-state-calculation) .

When the global cluster state changes, [a script can be triggered](xref:NodeRecovery_Triggers#global-state-change) on the leader node to perform centralized cluster management actions.

## Network splits

Global outage detection requires at least three nodes and will only be active when **more than half of the total nodes** in the cluster can reach each other. This majority requirement helps prevent a network split from causing conflicting cluster decisions (also known as a "split-brain problem"). Refer to the [examples below](#examples) for more insight in this behavior.

At all times, each individual node will still calculate and update its local view of the cluster, and it can still [trigger a script](xref:NodeRecovery_Triggers) when this local view changes.

The majority requirement applies to global detection and its scripts, not to all automatic or user-initiated actions. Before intervening manually, use independent information to establish which nodes are running and coordinate with others and any configured automation to avoid conflicting actions. A manual action does not by itself guarantee that it is safe or that the required resources are available.

Local detection can be used in a two-node setup to let the nodes work together and provide redundancy when one of the servers fails. However, during a network split, both nodes can independently detect a change in their local view and take conflicting actions, so make sure to take this split-brain risk into consideration if you use local detection.

### Examples

- There will be no global detection while a **four-node cluster** is temporarily split up into two parts of two nodes each.

- If a **six-node cluster** gets split into a group of four nodes and a group of two nodes because of a network split, the group of four nodes will still calculate the global state while reporting the other two nodes as being in outage.

- In the following **three-node cluster**, node A cannot tell whether nodes B and C are down or just unreachable. Since B and C can still reach each other, they form a majority and can elect a leader to calculate the global state and trigger a configured global state change script. Node A cannot do so on its own. If B and C were actually down, node A would still be unable to form a majority and trigger a global state change script.

  ![Three-node network split showing why global outage detection requires a majority and how conflicting actions can occur](~/dataminer/images/NodeRecovery_NetworkSplit.svg)
