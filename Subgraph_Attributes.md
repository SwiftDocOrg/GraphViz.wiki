# Subgraph.Attributes

``` swift
public struct Attributes: Hashable
```

## Inheritance

`Hashable`

## Properties

### `` `class` ``

Unofficial, but supported by certain output formats, like svg.

``` swift
var `class`: String?
```

### `ordering`

If the value of the attribute is "out", then the outedges of a node, that is, edges with the node as its tail node, must appear left-to-right in the same order in which they are defined in the input. If the value of the attribute is "in", then the inedges of a node must appear left-to-right in the same order in which they are defined in the input. If defined as a graph or subgraph attribute, the value is applied to all nodes in the graph or subgraph. Note that the graph attribute takes precedence over the node attribute.

``` swift
var ordering: Ordering?
```

### `sortValue`

If packmode indicates an array packing, this attribute specifies an insertion order among the components, with smaller values inserted first.

``` swift
var sortValue: Int?
```

> GCN    int    0    0

### `shape`

``` swift
var shape: Node.Shape?
```

### `style`

``` swift
var style: Style?
```

> Defines the graphic style on an object.

### `size`

The node size set by height and width is kept fixed and not expanded to contain the text label.

``` swift
var size: Size?
```

### `backgroundColor`

``` swift
var backgroundColor: Color?
```

> The shape of a node.
> When attached to the root graph, this color is used as the background for entire canvas. For a cluster, it is used as the initial background for the cluster. If a cluster has a filled style, the cluster's fillcolor will overlay the background color.

### `borderColor`

``` swift
var borderColor: Color?
```

> Basic drawing color for graphics.
> penColor
> Color used to draw the bounding box around a cluster. If pencolor is not defined, color is used. If this is not defined, bgcolor is used. If this is not defined, the default is used.
> Note that a cluster inherits the root graph's attributes if defined. Thus, if the root graph has defined a pencolor, this will override a color or bgcolor attribute set for the cluster.

### `borderWidth`

penwidth
Specifies the width of the pen, in points, used to draw lines and curves, including the boundaries of edges and clusters. The value is inherited by subclusters. It has no effect on text.

``` swift
var borderWidth: Double?
```

### `fillColor`

``` swift
var fillColor: Color?
```

> Important: Setting fillColor sets \`style\` to .filled; setting \`nil\` fillColor sets \`style\` to \`nil\`

### `href`

``` swift
var href: String?
```

### `url`

``` swift
var url: URL?
```

### `fontName`

``` swift
var fontName: String?
```

> The name of the used font. (System dependend)
> The font size for object labels.

### `fontSize`

``` swift
var fontSize: Double?
```

### `textColor`

``` swift
var textColor: Color?
```

> The font color for object labels.

### `labelFloat`

``` swift
var labelFloat: Bool?
```

> If true, allows edge labels to be less constrained in position. In particular, it may appear on top of other edges

### `noJustify`

By default, the justification of multi-line labels is done within the largest context that makes sense. Thus, in the label of a polygonal node, a left-justified line will align with the left side of the node (shifted by the prescribed margin). In record nodes, left-justified line will line up with the left side of the enclosing column of fields. If nojustify is "true", multi-line labels will be justified in the context of itself. For example, if the attribute is set, the first label line is long, and the second is shorter and left-justified, the second will align with the left-most character in the first line, regardless of how large the node might be.

``` swift
var noJustify: Bool?
```

### `constraint`

If false, the edge is not used in ranking the nodes.

``` swift
var constraint: Bool?
```

Normally, edges are used to place the nodes on ranks. In the second graph below, all nodes were placed on different ranks. In the first example, the edge b -\> c does not add a constraint during rank assignment, so the only constraints are that a be above b and c.

### `decorate`

If true, the edge label is attached to the edge by a 2-segment polyline, underlining the label, then going to the closest point of spline.

``` swift
var decorate: Bool?
```

### `arrowSize`

Multiplicative scale factor for arrowheads.

``` swift
var arrowSize: Double?
```

### `head`

``` swift
var head: Edge.Arrow?
```

### `tail`

``` swift
var tail: Edge.Arrow?
```

### `rank`

Rank constraints on the nodes in a subgraph. If rank="same", all nodes are placed on the same rank. If rank="min", all nodes are placed on the minimum rank. If rank="source", all nodes are placed on the minimum rank, and the only nodes on the minimum rank belong to some subgraph whose rank attribute is "source" or "min". Analogous criteria hold for rank="max" and rank="sink". (Note: the minimum rank is topmost or leftmost, and the maximum rank is bottommost or rightmost.)

``` swift
var rank: Rank?
```

> dot only

### `area`

Indicates the preferred area for a node or empty cluster when laid out by patchwork.
1.0    \>0    patchwork only

``` swift
var area: Double?
```

### `arrayValue`

``` swift
var arrayValue: [Attributable]
```

### `dictionaryValue`

``` swift
var dictionaryValue: [String: Any]
```
