This page assumes that you have read the [`OcTree` wiki page](https://github.com/MattCouer/static_quadtrees_and_octrees/wiki/OcTree/).

From [Wikipedia:Z-Order Curve](https://en.wikipedia.org/wiki/Z-order_curve)
>In [mathematical analysis](https://en.wikipedia.org/wiki/Mathematical_analysis) and [computer science](https://en.wikipedia.org/wiki/Computer_science), [functions](https://en.wikipedia.org/wiki/Function_(mathematics)) which are Z-order, Lebesgue curve, Morton [space-filling curve](https://en.wikipedia.org/wiki/Space-filling_curve),[[1]](https://en.wikipedia.org/wiki/Z-order_curve#cite_note-1) Morton order or Morton code map [multidimensional data to one dimension](https://en.wikipedia.org/wiki/Space-filling_curve) while preserving locality of the data points (two points close together in multidimensions with high probability lie also close together in Morton order).The z-value of a point in multidimensions is simply calculated by bit interleaving the [binary](https://en.wikipedia.org/wiki/Binary_code) representations of its coordinate values.

The major difference that a `ZOcTree` has with an `OcTree` is that the former has it's octants represented by a point on a Z-order curve and an `int` representing it's depth in the tree. That means each octant does not have to be represented by such a large structure in memory.

Another thing to note is that in this implementation unlike `OcTree`s, `ZOcTree`s are uniform in subdivision. What this means is that you cannot divide a octant any more than any other octant of the same depth.

This pair that represents an octant is represented by a type of `ZLocationalCode`\
It's point and depth can be retrieved from the properties `morton_code` and `depth` respectively.

In order to create an `ZOcTree`:
```gdscript
func _ready() -> void:
	var zoctree : ZOcTree = ZOcTree.create(5, Vector3.ZERO, 50)
```

The static function `ZOcTree.create(total_depth : int, initial_octant_center : Vector3, initial_octant_span : float)` \
specifies the maximum depth, center and span of the octree.

Now any calls that query this `ZOcTree` with a `ZLocationalCode` that has a depth greater than 5 will return null (or a result 0'd in value if appropriate) and print an error.

In order to change these values we can call `split(total_depth : int)` and `readjust(initial_octant_center : Vector3, initial_octant_span : float)`

The depth of an `ZOcTree` can be retrieved by calling `find_depth()`

A `ZOcTree` has a number of functions to query it's data, most of which falls into one of the two classes:
* One that returns a `ZLocationalCode` that represents an octant of the `ZOcTree` at a particular depth
* One that takes a `ZLocationalCode` as an argument and returns information relevant to that octant


***


```gdscript 
cell_that_contains_point(point: Vector3, at_depth: int) -> ZLocationalCode
```
Returns a code for an octant at depth `at_depth` that contains the point `point`\
`at_depth` must be in the bounds of 0 and `find_depth()`
```gdscript 
find_neighbor_of_equal_depth(octant: ZLocationalCode, neighbor : int) -> ZLocationalCode
```
Returns the neighbor of the octant found at code `octant` in the direction of `neighbor`.\
`neighbor` is specified by one of the enum `ZOcTree.OCTANT_NEIGHBOR`
```gdscript 
find_neighbors_of_equal_depth(octant: ZLocationalCode, neighbors : Array[int]) -> Array[ZLocationalCode]
```
Returns the neighbors of the octant found at code `octant` in the directions of `neighbors`.\
Each value of `neighbors` is specified by one of the enum `ZOcTree.OCTANT_NEIGHBOR`

```gdscript 
get_bit_upper_bound() -> int
```
Returns the greatest power of two that is permissible in a decoded morton code

```gdscript 
get_cell_center(octant: ZLocationalCode) -> Vector3 
```
Returns the position of the octant found at code `octant`

```gdscript 
get_cell_children(octant: ZLocationalCode) -> Array[ZLocationalCode]
```
Returns the children of the octant found at code `octant`.\
Returns `null` if depth of `octant` is `find_depth()` as it will be a leaf node


```gdscript 
get_cell_parent(octant: ZLocationalCode) -> ZLocationalCode
```
Returns the parent of the octant found at code `octant`.
Returns `null` if depth of `octant` is 0

```gdscript 
get_cell_span(depth: int) -> float Array[ZLocationalCode]
```
Returns the span of the octant found at code `octant`. \
You need only specify the depth as `ZOcTree`s are uniform at each level of depth

```gdscript 
layout_leaves() -> Array[ZLocationalCode] 
```
Returns an array of codes the represent the octants of the tree that have a depth equal to `find_depth()` which is the depth of the `ZOcTree`

```gdscript 
leaf_that_contains_point(point: Vector3) -> ZLocationalCode
```
Returns a code for an leaf octant at depth `find_depth()` that contains the point `point`

***

In order to display your `ZOcTree` you can use `gen_arrays(int : at_depth)` and `gen_z_arrays(int : at_depth)`\
They both return an Array of size `Mesh.ARRAY_MAX` which have it's indices and vertices filled with the appropriate data\
in order to draw the octants Z-order curve at depth `at_depth` respectively.

```gdscript 
func _ready() -> void:
	(...)
	var zoctree_octants_mesh : ArrayMesh = ArrayMesh.new()
	zoctree_octants_mesh.add_surface_from_arrays(Mesh.PRIMITIVE_LINES, zoctree.gen_arrays(2))
	var zoctree_curve_mesh : ArrayMesh = ArrayMesh.new()
	zoctree_curve_mesh.add_surface_from_arrays(Mesh.PRIMITIVE_LINES, zoctree.gen_z_arrays(2))
	#Material for ensured visibility
	var zoctree_octants_mat : StandardMaterial3D = StandardMaterial3D.new()
	zoctree_octants_mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	zoctree_octants_mat.albedo_color = Color.WHITE
	var zoctree_curve_mat : StandardMaterial3D = StandardMaterial3D.new()
	zoctree_curve_mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	zoctree_curve_mat.albedo_color = Color.RED
	zoctree_octants_mesh.surface_set_material(0, zoctree_octants_mat)
	zoctree_curve_mesh.surface_set_material(0, zoctree_curve_mat)

	var zoctree_octants_mi : MeshInstance3D = MeshInstance3D.new()
	zoctree_octants_mi.mesh = zoctree_octants_mesh
	var zoctree_curve_mi : MeshInstance3D = MeshInstance3D.new()
	zoctree_curve_mi.mesh = zoctree_curve_mesh
	add_child(zoctree_octants_mi)
	add_child(zoctree_curve_mi)
```
Result:
![The result of zoctree split](https://i.imgur.com/WvCpfS1.png)