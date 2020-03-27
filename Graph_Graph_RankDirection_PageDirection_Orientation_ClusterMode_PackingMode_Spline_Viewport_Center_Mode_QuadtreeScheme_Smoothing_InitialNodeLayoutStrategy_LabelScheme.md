# Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode.Spline.Viewport.Center.Mode.QuadtreeScheme.Smoothing.InitialNodeLayoutStrategy.LabelScheme

label\_scheme
The value indicates whether to treat a node whose name has the form |edgelabel|\* as a special node representing an edge label. The default (0) produces no effect. If the attribute is set to 1, sfdp uses a penalty-based method to make that kind of node close to the center of its neighbor. With a value of 2, sfdp uses a penalty-based method to make that kind of node close to the old center of its neighbor. Finally, a value of 3 invokes a two-step process of overlap removal and straightening.

``` swift
public enum LabelScheme
```

> 
> 
> ``` 
> int    0    0    sfdp only
> ```

## Inheritance

`Hashable`, `Int`

## Nested Types

[`Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode.Spline.Viewport.Center.Mode.QuadtreeScheme.Smoothing.InitialNodeLayoutStrategy.LabelScheme.OutputOrder`](Graph_Graph_RankDirection_PageDirection_Orientation_ClusterMode_PackingMode_Spline_Viewport_Center_Mode_QuadtreeScheme_Smoothing_InitialNodeLayoutStrategy_LabelScheme_OutputOrder)

## Enumeration Cases

## default

``` swift
case default
```

## one

``` swift
case one
```

## three

``` swift
case three
```

## two

``` swift
case two
```
