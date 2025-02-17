From [Wikipedia:Octree](https://en.wikipedia.org/wiki/Octree):
>An octree is a [tree data structure](https://en.wikipedia.org/wiki/Tree_data_structure) in which each [internal node](https://en.wikipedia.org/wiki/Internal_node) has exactly eight [children](https://en.wikipedia.org/wiki/Child_node). Octrees are most often used to partition a [three-dimensional space](https://en.wikipedia.org/wiki/Three-dimensional_space) by [recursively subdividing](https://en.wikipedia.org/wiki/Recursive_subdivision) it into eight [octants](https://en.wikipedia.org/wiki/Octant_(geometry)). Octrees are the three-dimensional analog of [quadtrees](https://en.wikipedia.org/wiki/Quadtree). The word is derived from oct (Greek root meaning "eight") + tree. Octrees are often used in [3D graphics](https://en.wikipedia.org/wiki/3D_graphics) and 3D [game engines](https://en.wikipedia.org/wiki/Game_engine).

In our case nodes are cells and the internal cells of an octree are cubes with a specified center and span.Also, the terms splitting and subdividing will be used interchangeably.

This section will be a quick-start on how to create, subdivide an OcTree according to custom conditions and then display the result. In order to have a more in-depth explanation of some concepts and learn how to give your octants custom data please refer to the sidebar.

We will doing this inside of a `_ready()` function of any Redot `Node`.

Before creating an `OcTree` structure we need to create it's root which is of the type `OcTreeOctant`:

```gdscript
func _ready() -> void:
	var octree_root : OcTreeOctant = OcTreeOctant.new()
	octree_root.center = Vector3.ZERO
	octree_root.span = 25
```

Here we've created an `OcTreeOctant` with a position at the world origin and a span of 25. A span of any cell is it's distance from it's center.
The position and span of the root will matter when displaying the `OcTree` and of course when we want to spatially query it or it's children.
It's immediate children will be affected as they will be a subdivision of root, and in turn their children will be affected by the resulting center and span, until finally the maximum depth is reached.

Now we will create an `OcTree` and make it's root the octant we've just created.

```gdscript
func _ready() -> void:
	(...)
	var octree : OcTree = OcTree.new()
	octree.root = octree_root
	octree.maximum_depth = 3
```

This extra property we've assigned, maximum_depth, is the amount of subdivision that is allowed of any splitting operation done by the `OcTree`. This will help preserve memory if you're not entirely sure what the result of your splitting operation will look like. There is currently no limit on this property so be careful and start from small numbers.

There are two splitting operations of an `OcTree`:
1. `split_on_condition(condition : Callable) -> void`
2. `split_on_cell(condition_on_cell : Callable) -> void`

Each operation is to be only called once. The both iterate first the root and if any children nodes are created then those children are iterated and may be split.

`split_on_condition(condition : Callable) -> void` takes as an argument a `Callable` that takes no arguments and returns a `bool`. The `OcTree` will call the `Callable` and each time that the condition returns true the `OcTree` subdivides the `OcTreeOctant` it is currently iterated on.

`split_on_cell(condition_on_cell : Callable) -> void` takes as an argument a `Callable` that takes one argument of type `QuadTreeQuadrant` and returns a `bool`. The `OcTree` will call the `Callable` and pass in the `OcTreeOctant` it is iterated upon as the argument. Each time that the condition returns true the `OcTree` subdivides the `OcTreeOctant` it is currently iterated on.

These operations will recurse onto the children cells until the conditions return false or until the maximum_depth is reached.

A simple example of `split_on_condition`:
```gdscript
func _ready() -> void:
	(...)
	octree.split_on_condition(func() -> bool: return true)
```

As the `Callable` always returns true the `OcTree` will subdivide until the maximum depth is reached.

For `split_on_cell`:
```gdscript
func _ready() -> void:
	(...)
	octree.split_on_cell(func(cell : OcTreeOctant) -> bool: return cell.contains_point(Vector3.ZERO))
```

Now the `OcTree` will only split if the current octant contains the world origin within it's bounds. As `contains_point()` is inclusive this will subdivide quite a few times.

In each case you can call `octree.cell_count()` to return the number of cells that the `OcTree` now has.\
As well, you can call `octree.find_depth()` to see the deepest level that the `OcTree` has reached.

But for a more visual understanding we would want to display our `OcTree`. `OcTree`s are displayed by adding to the current scene a `MeshInstance3D` that contains an `ArrayMesh` of primitive type `Mesh.PRIMITIVE_LINES` which in turns contains as vertices the 8 points of each octant. To generate the necessary arrays for the `ArrayMesh` we call `octree.gen_arrays()`:

```gdscript
func _ready() -> void:
	(...)
	var octree_mesh : ArrayMesh = ArrayMesh.new()
	octree_mesh.add_surface_from_arrays(Mesh.PRIMITIVE_LINES, octree.gen_arrays())
	#Material for ensured visibility
	var octree_mat : StandardMaterial3D = StandardMaterial3D.new()
	octree_mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	octree_mat.albedo_color = Color.SKY_BLUE
	octree_mesh.surface_set_material(0, octree_mat)

	var octree_mi : MeshInstance3D = MeshInstance3D.new()
	octree_mi.mesh = octree_mesh
	add_child(octree_mi)
```
The result of `split_on_condition`
![The result of split on condition](https://i.imgur.com/HSVh9qS.png)
The result of `split_on_cell`
![The result of split on cell](https://i.imgur.com/4rWuzh2.png)

The relevant code of this page:
```gdscript
func _ready() -> void:
	var octree_root : OcTreeOctant = OcTreeOctant.new()
	octree_root.center = Vector3.ZERO
	octree_root.span = 25
	var octree : OcTree = OcTree.new()
	octree.root = octree_root
	octree.maximum_depth = 3
	octree.split_on_condition(func() -> bool: return true)
	#octree.split_on_cell(func(cell : OcTreeOctant) -> bool: return cell.contains_point(Vector3.ZERO))
	var octree_mesh : ArrayMesh = ArrayMesh.new()
	octree_mesh.add_surface_from_arrays(Mesh.PRIMITIVE_LINES, octree.gen_arrays())
	#Material for ensured visibility
	var octree_mat : StandardMaterial3D = StandardMaterial3D.new()
	octree_mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	octree_mat.albedo_color = Color.SKY_BLUE
	octree_mesh.surface_set_material(0, octree_mat)

	var octree_mi : MeshInstance3D = MeshInstance3D.new()
	octree_mi.mesh = octree_mesh
	add_child(octree_mi)
```