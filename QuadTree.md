From [Wikipedia:Quadtree](https://en.wikipedia.org/wiki/Quadtree):
>A quadtree is a [tree data structure](https://en.wikipedia.org/wiki/Tree_data_structure) in which each internal node has exactly four children. Quadtrees are the two-dimensional analog of [octrees](https://en.wikipedia.org/wiki/Octree) and are most often used to partition a two-dimensional space by recursively subdividing it into four quadrants or regions. The data associated with a leaf cell varies by application, but the leaf cell represents a "unit of interesting spatial information".

In our case nodes are cells and the internal cells of an quadtree are cubes with a specified center and span.Also, the terms splitting and subdividing will be used interchangeably.

This section will be a quick-start on how to create, subdivide an QuadTree according to custom conditions and then display the result. In order to have a more in-depth explanation of some concepts and learn how to give your quadrants custom data please refer to the sidebar.

We will doing this inside of a `_ready()` function of any Redot `Node`.

Before creating an `QuadTree ` structure we need to create it's root which is of the type `QuadTreeQuadrant`:

```gdscript
func _ready() -> void:
	var quadtree_root : QuadTreeQuadrant = QuadTreeQuadrant.new()
	quadtree_root.center = Vector2.ZERO
	quadtree_root.span = 500
```

Here we've created an `QuadTreeQuadrant` with a position at the world origin and a span of 25. A span of any cell is it's distance from it's center.
The position and span of the root will matter when displaying the `QuadTree` and of course when we want to spatially query it or it's children.
It's immediate children will be affected as they will be a subdivision of root, and in turn their children will be affected by the resulting center and span, until finally the maximum depth is reached.

Now we will create an `QuadTree` and make it's root the quadrant we've just created.

```gdscript
func _ready() -> void:
	(...)
	var quadtree : QuadTree = QuadTree.new()
	quadtree.root = quadtree_root
	quadtree.maximum_depth = 3
```

This extra property we've assigned, maximum_depth, is the amount of subdivision that is allowed of any splitting operation done by the `QuadTree`. This will help preserve memory if you're not entirely sure what the result of your splitting operation will look like. There is currently no limit on this property so be careful and start from small numbers.

There are two splitting operations of an `QuadTree`:
1. `split_on_condition(condition : Callable) -> void`
2. `split_on_cell(condition_on_cell : Callable) -> void`

Each operation is to be only called once. The both iterate first the root and if any children nodes are created then those children are iterated and may be split.

`split_on_condition(condition : Callable) -> void` takes as an argument a `Callable` that takes no arguments and returns a `bool`. The `QuadTree` will call the `Callable` and each time that the condition returns true the `QuadTree` subdivides the `QuadTreeQuadrant` it is currently iterated on.

`split_on_cell(condition_on_cell : Callable) -> void` takes as an argument a `Callable` that takes one argument of type `QuadTreeQuadrant` and returns a `bool`. The `QuadTree` will call the `Callable` and pass in the `QuadTreeQuadrant` it is iterated upon as the argument. Each time that the condition returns true the `QuadTree` subdivides the `QuadTreeQuadrant` it is currently iterated on.

These operations will recurse onto the children cells until the conditions return false or until the maximum_depth is reached.

A simple example of `split_on_condition`:
```gdscript
func _ready() -> void:
	(...)
	quadtree.split_on_condition(func() -> bool: return true)
```

As the `Callable` always returns true the `QuadTree` will subdivide until the maximum depth is reached.

For `split_on_cell`:
```gdscript
func _ready() -> void:
	(...)
	quadtree.split_on_cell(func(cell : QuadTreeQuadrant) -> bool: return cell.contains_point(Vector2.ZERO))
```

Now the `QuadTree` will only split if the current quadrant contains the world origin within it's bounds. As `contains_point()` is inclusive this will subdivide quite a few times.

In each case you can call `quadtree.cell_count()` to return the number of cells that the `QuadTree` now has.\
As well, you can call `quadtree.find_depth()` to see the deepest level that the `QuadTree` has reached.