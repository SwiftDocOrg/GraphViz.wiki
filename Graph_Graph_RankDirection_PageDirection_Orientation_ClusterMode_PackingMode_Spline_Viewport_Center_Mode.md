# Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode.Spline.Viewport.Center.Mode

Technique for optimizing the layout. For neato, if mode is "major", neato uses stress majorization. If mode is "KK", neato uses a version of the gradient descent method. The only advantage to the latter technique is that it is sometimes appreciably faster for small (number of nodes `<` 100) graphs. A significant disadvantage is that it may cycle.
There are two experimental modes in neato, "hier", which adds a top-down directionality similar to the layout used in dot, and "ipsep", which allows the graph to specify minimum vertical and horizontal distances between nodes. (See the sep attribute.)

``` swift
public enum Mode
```

For sfdp, the default mode is "spring", which corresponds to using a spring-electrical model. Setting mode to "maxent" causes a similar model to be run but one that also takes into account edge lengths specified by the "len" attribute.

## Inheritance

`String`

## Nested Types

[`Graph.Graph.RankDirection.PageDirection.Orientation.ClusterMode.PackingMode.Spline.Viewport.Center.Mode.QuadtreeScheme`](Graph_Graph_RankDirection_PageDirection_Orientation_ClusterMode_PackingMode_Spline_Viewport_Center_Mode_QuadtreeScheme)

## Enumeration Cases

## hier

``` swift
case hier
```

## ipsep

``` swift
case ipsep
```

## kk

``` swift
case kk
```

## major

``` swift
case major
```

## maxent

``` swift
case maxent
```

## spring

``` swift
case spring
```
