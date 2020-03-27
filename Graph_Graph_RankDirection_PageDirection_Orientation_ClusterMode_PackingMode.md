# Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode

"node", "clust" , "graph"
The modes "node", "clust" or "graph" specify that the components should be packed together tightly, using the specified granularity. A value of "node" causes packing at the node and edge level, with no overlapping of these objects. This produces a layout with the least area, but it also allows interleaving, where a node of one component may lie between two nodes in another component. A value of "graph" does a packing using the bounding box of the component. Thus, there will be a rectangular region around a component free of elements of any other component. A value of "clust" guarantees that top-level clusters are kept intact. What effect a value has also depends on the layout algorithm. For example, neato does not support clusters, so a value of "clust" will have the same effect as the default "node" value.

``` swift
public enum PackingMode
```

> Important: The mode "array(\_flag)?(%d)?" is unsupported.

## Inheritance

`String`

## Nested Types

[`Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode.Spline`](Graph_Graph_RankDirection_PageDirection_Orientation_ClusterMode_PackingMode_Spline)

## Enumeration Cases

## cluster

``` swift
case cluster
```

## graph

``` swift
case graph
```

## node

``` swift
case node
```
