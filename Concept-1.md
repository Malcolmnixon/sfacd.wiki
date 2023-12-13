# High Level Process
The following steps constitute the behavior of the first concept.

## 1. Loading
This is simply to load the mesh data - also the vertices are deduplicated using a map/dictionary approach to identify unique vertices.

## 2. Separate Objects
In this phase contiguous meshes are separated into unique objects for individual processing. Two faces are considered part of the same object if they are connected by a "Manifold Edge" (only two faces). This should result in accurately separating:

- Totally separate objects
- Surface decorator features (non watertight meshes to enhance a surface)

## 3. Prune Empty
This simply discards any objects that do not represent a volume - this can be meshes consisting of a single face, or multiple faces all planar.

## 4. Make Watertight
This is done by:
1. Identifying closed loops of boundary edges (the edge of the hole)
2. Triangulate the holes (TBD)

## 5. Walking Cutting Plane
In this approach an "extrema" point is selected to start a cutting-plane which is then walked further into the mesh. At each step the plane is stepped in only as far as to allow one more vertex into the cut-target. NOTE - this may result in other disparate parts of the mesh intersecting with the cutting-plane but these should be ignored. This is essentially a flood-fill algorithm starting from the seed extrema. The process terminates when the introduction of any new vertex would result in the mesh going non-convex. At this point the identified part of the mesh is separated and extracted to make a convex chunk and the process is repeated. Randomly trying different starting extrema may result in better decomposition.
