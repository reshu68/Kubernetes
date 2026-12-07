# Kubernetes Affinity and Anti-Affinity

## Overview

Kubernetes Affinity is a scheduling mechanism that provides greater control over Pod placement based on node labels and existing Pod labels.

| Scheduling Mechanism | Purpose |
|---|---|
| Node Affinity | Schedule Pods on specific nodes based on node labels |
| Pod Affinity | Schedule Pods close to other Pods |
| Pod Anti-Affinity | Schedule Pods away from other Pods |

## 1. Node Affinity

Node Affinity provides advanced scheduling capabilities compared to nodeSelector by supporting multiple conditions, logical operators and scheduling preferences.

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: app
              operator: In
              values:
                - node701
```

### Understanding the configuration

| Field | Purpose |
|---|---|
| nodeAffinity | Defines scheduling conditions based on node labels |
| nodeSelectorTerms | Defines a collection of node selection conditions |
| matchExpressions | Specifies label-based matching conditions |
| key | Node label key to evaluate |
| operator | Defines how the label is evaluated |
| values | Expected label values |

### Why nodeSelectorTerms?

It allows the Scheduler to evaluate multiple node selection conditions.

- Multiple nodeSelectorTerms follow OR logic.
- Multiple matchExpressions within a single term follow AND logic.

### Why use the In operator?

The In operator allows matching against one or more label values.

```yaml
operator: In
values:
  - node701
  - node702
```

The Scheduler considers nodes having either of these label values.

### Supported operators

 In --------------> Matches any specified label value |
 NotIn------------>Excludes specified label values |
 Exists----------->Checks whether the label key exists |
 DoesNotExist----->Checks whether the label key is absent |
 Gt--------------->Greater than a specified integer |
 Lt---------------> Less than a specified integer |

### Internal workflow

1. The Scheduler identifies an unscheduled Pod.
2. Reads the Node Affinity configuration.
3. Evaluates available node labels.
4. Filters nodes that do not satisfy mandatory conditions.
5. Scores eligible nodes using scheduling plugins.
6. Selects a suitable node and submits the binding to the API Server.
7. The kubelet on the selected node creates the Pod.

## 2. Pod Affinity

Pod Affinity schedules Pods within the same topology domain as existing Pods having specific labels.


affinity:
  podAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app
              operator: In
              values:
                - normalPod
        topologyKey: kubernetes.io/hostname

### Why labelSelector?

The labelSelector identifies existing Pods based on their labels rather than their Pod names.

Both the label key and value must satisfy the configured condition.

By default, matching Pods are evaluated within the same namespace.

### Why topologyKey?

The labelSelector identifies which Pods to consider, but topologyKey determines how close the new Pod should be to those Pods.

kubernetes.io/hostname ----------------------> Same node |
topology.kubernetes.io/zone------------------> Same availability zone |
topology.kubernetes.io/region---------------->Same region |

The topologyKey references a node label. Nodes sharing the same value for that label belong to the same topology domain.

### Why does Node Affinity not require topologyKey?

Node Affinity directly evaluates node labels.

Pod Affinity evaluates existing Pod labels and therefore requires a topologyKey to determine the relationship between their node locations.

### Internal workflow

1. The Scheduler identifies an unscheduled Pod.
2. Reads the Pod Affinity configuration.
3. Identifies existing Pods matching the labelSelector.
4. Determines their topology domains using topologyKey.
5. Filters nodes that do not satisfy the affinity condition.
6. Selects a suitable eligible node.
7. The kubelet creates the Pod.

## 3. Pod Anti-Affinity

Pod Anti-Affinity schedules Pods away from existing Pods having specific labels.

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app
              operator: In
              values:
                - normalPod
        topologyKey: kubernetes.io/hostname
```

With this configuration, the Scheduler avoids nodes containing Pods with the label app=normalPod.

### Internal workflow

1. The Scheduler reads the Pod Anti-Affinity configuration.
2. Identifies existing Pods matching the labelSelector.
3. Determines their topology domains.
4. Filters nodes belonging to those domains.
5. Scores the remaining eligible nodes.
6. Schedules the Pod on a suitable node.

### Production use case

Pod Anti-Affinity helps distribute application replicas across different worker nodes, reducing the impact of a single-node failure and improving application availability.

## 4. Required vs Preferred Scheduling

### requiredDuringSchedulingIgnoredDuringExecution

A mandatory scheduling condition.

If no eligible node satisfies the condition, the Pod remains in the Pending state.

### preferredDuringSchedulingIgnoredDuringExecution

A preferred scheduling condition.

The Scheduler gives additional preference to matching nodes but can select another eligible node.

The weight field accepts values from 1 to 100 and determines the strength of the preference.

### Why IgnoredDuringExecution?

Affinity rules are evaluated during scheduling.

If node or Pod labels change after scheduling, Kubernetes does not automatically evict the running Pod solely because the affinity condition is no longer satisfied.

## 5. Comparison

| Feature | Node Affinity | Pod Affinity | Pod Anti-Affinity |
Evaluates--- Node labels | Pod labels | Pod labels |
| Required rule structure | nodeSelectorTerms | labelSelector | labelSelector |
| topologyKey | Not applicable | Required | Required |
| Required rules | Supported | Supported | Supported |
| Preferred rules | Supported | Supported | Supported |
| Primary purpose | Node selection | Pod co-location | Pod distribution |

## 6. Repository Structure
Affinities/
├── pod.yml
├── nodeAffinity.yml
├── podAffinity.yml
├── podAntiAffinity.yml
└── README.md


