# Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode.Spline.Viewport.Center.Mode.QuadtreeScheme.Smoothing.InitialNodeLayoutStrategy.LabelScheme.OutputOrder

"breadthfirst","nodesfirst","edgesfirst" These specify the order in which nodes and edges are drawn in concrete output. The default "breadthfirst" is the simplest, but when the graph layout does not avoid edge-node overlap, this mode will sometimes have edges drawn over nodes and sometimes on top of nodes. If the mode "nodesfirst" is chosen, all nodes are drawn first, followed by the edges. This guarantees an edge-node overlap will not be mistaken for an edge ending at a node. On the other hand, usually for aesthetic reasons, it may be desirable that all edges appear beneath nodes, even if the resulting drawing is ambiguous. This can be achieved by choosing "edgesfirst".

``` swift
public enum OutputOrder
```

## Inheritance

`Hashable`, `String`

## Nested Types

[`Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode.Spline.Viewport.Center.Mode.QuadtreeScheme.Smoothing.InitialNodeLayoutStrategy.LabelScheme.OutputOrder.FontNamingConvention`](Graph_Graph_RankDirection_PageDirection_Orientation_ClusterMode_PackingMode_Spline_Viewport_Center_Mode_QuadtreeScheme_Smoothing_InitialNodeLayoutStrategy_LabelScheme_OutputOrder_FontNamingConvention)

## Enumeration Cases

## breadthFirst

``` swift
case breadthFirst
```

## edgesFirst

``` swift
case edgesFirst
```

## nodesFirst

``` swift
case nodesFirst
```
