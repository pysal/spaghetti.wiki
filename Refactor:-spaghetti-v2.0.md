## PLEASE ADD TO THIS DOCUMENT AS NECESSARY

----------------------------------------------

## Initial ideas (James)
### Intro:
The [`pysal`](http://pysal.org) submodule `spaghetti` originated from `network` before [`pandas`](https://pandas.pydata.org) had been considered as a dependency in `pysal` and prior to the reorganization that transformed the project from a single monolithic package into [a group of confederated submodules](https://github.com/pysal/pysal/blob/master/MIGRATING.md#porting-your-code) linked with [`libpysal`](https://libpysal.readthedocs.io/en/latest/). Through the new structure submodule maintainers are given the freedom to add external dependencies, a practice that was previously discouraged. 

### Potential inclusions as dependencies include:
 - [`osmnx`](https://github.com/gboeing/osmnx) — [OpenStreetMap](https://www.openstreetmap.org/#map=4/38.01/-95.84) + [`networkx`](https://networkx.github.io)
 - [`pandana`](https://udst.github.io/pandana/index.html) — `pandas` for network analysis
 - [`snkit`](https://github.com/tomalrussell/snkit) — a spatial networks toolkit ([#368](https://github.com/pysal/spaghetti/issues/368))
 - others? feel free to add!

### Keys:
 - maintain support for native `pysal` objects/geometries while including the option for serious performance improvements made possible through external libraries
   - Improved support for PySAL geometries in [`v1.4.1`](https://github.com/pysal/spaghetti/releases/tag/v1.4.1)
 - simplify and generally refactor code base
 - strengthen ties to `libpysal` where possible to ensure DRY programming
    - example: [`spaghetti.util.compute_length()`](https://github.com/pysal/spaghetti/blob/e9d31e0c2fa937583fab225c8093955c757cd27c/spaghetti/util.py#L19-L49) vs. [`libpysal.cg.standalone.get_points_dist()`](https://github.com/pysal/libpysal/blob/ed098ea900bde6a9913b96e162d64a72a9615e11/libpysal/cg/standalone.py#L467-L488) 


---------------------------------


## 2020-01-31 thoughts (James)
* store all network segments (one per record) (pandas.DataFrame)
* network segment endpoints as graph nodes
* do not record degree-2 vertices (check Okabe naming)
  * network retains original spatial structure (`libpysal.cg.Chain` / `shapely.geometry.LineString`)
  * graph expresses only
    1. relationship between nodes; and
    2. distance between nodes (sure to non-euclidean nature of network (segments?)
* snapping should be available to `libpysal.cg.Chain`
* snapping can be a lookup by nearest endpoint (dissertation code: [`snap_to_nearest`](https://github.com/jGaboardi/jGaboardi_dissertation/blob/a5ff5a9b88aeaca131a3e780fb449a95e3187d01/code/at1866_Master/sauce.py#L3373)
* quadrat search for intersections (dissertation code: [`get_intersections`](https://github.com/jGaboardi/jGaboardi_dissertation/blob/a5ff5a9b88aeaca131a3e780fb449a95e3187d01/code/at1866_Master/allocation.py#L1407))
* must include node insertion for snapping/network voronoi
  * shortest path calculation is **MUCH** faster with [dijkstra](https://github.com/pysal/spaghetti/blob/ab06908072fd03d4c38cc4fff926cacb608002d2/spaghetti/util.py#L168) from points within a network than from [nearest snapped](https://github.com/pysal/spaghetti/blob/ab06908072fd03d4c38cc4fff926cacb608002d2/spaghetti/network.py#L1634)
  * this will also allow for [multisource dijkstra](https://github.com/pysal/spaghetti/issues/374), which in turn with allow for [network voronoi diagrams](https://github.com/pysal/spaghetti/issues/292)

- ek: the data structure you describe above is basically what pandana uses, and it also implements network node snapping and shortest pathfinding via contraction hierarchies rather than dijkstra (which is what give it such outstanding performance). Might we want to just build on those structures? Once [167](https://github.com/UDST/pandana/pull/167) is merged, it should also make the library more flexible to work with


---------------------------------


## 2021-08-09 thoughts (James)
* #### Giving this another push see issue [here](https://github.com/pysal/spaghetti/issues/646)
* #### See notes from PySAL meeting [here](https://hackmd.io/7tEl5UTnT6m709VTlt_HIw?both#Spatial-street-network-graph-consilidation-Martin)
* #### Thinking a potential solution will :
  * rely on `shapely` (`pygeos`) geometries through GeoPandas objects
    * spatial queries `.sindex.nearest()` (currently being [worked out?](https://github.com/geopandas/geopandas/pull/2053))
  * represent networks as two `GeoDataFrame` objects (nodes
  * include components of...
    * `momepy` --> `networkx`
      * graph generation
      * `gdf` --> `nx` (see [here](http://docs.momepy.org/en/stable/generated/momepy.gdf_to_nx.html#momepy.gdf_to_nx))
      * `nx` --> `gdf` (see [here](http://docs.momepy.org/en/stable/generated/momepy.nx_to_gdf.html#momepy.nx_to_gdf))
    * `networkx`
      * connected components
      * connectivity stats, etc.
      * shortest paths (see [here](https://networkx.org/documentation/stable/reference/algorithms/shortest_paths.html))
      * spanning trees (see [here](https://networkx.org/documentation/stable/reference/algorithms/tree.html#module-networkx.algorithms.tree.mst))
      * etc.
    * `snkit`
      * clean implementation (see [here](https://github.com/tomalrussell/snkit/blob/master/src/snkit/network.py))
    * [`pyrosm`](https://github.com/HTenkanen/pyrosm) and/or `osmnx`
      * fetching data when not provided? -- probably best to leave this separate?
    * [`pandana`](https://github.com/UDST/pandana)
      * already integrated with [`segregation`](https://github.com/pysal/segregation/blob/d5d96482edbb9e058603f2da33bf3d3e98c8561d/segregation/network/network.py#L49).
       
* #### Challenges
  * Associating observations with the network is probably the important aspect of `spaghetti`
    * The current implementation treats observations (`PointPattern`) separately than networks nodes. Since the observations are not network nodes, we can't use the traditional implementation of the dijkstra, which causes a *HUGE* time and memory leak.
  * Licensing
    * [`momepy`](https://github.com/martinfleis/momepy/blob/main/LICENSE) is MIT
    * [`snkit`](https://github.com/tomalrussell/snkit/blob/master/LICENSE) is MIT
    * [`osmnx`](https://github.com/gboeing/osmnx/blob/main/LICENSE.txt) is MIT
    * [`pandana`](https://github.com/UDST/pandana/blob/dev/LICENSE.txt) is AGPL-3.0
* #### Conceptual workflow
  * Data Input
    * streets/paths (lines) geodataframe or path {.shp, .gpkg+layer, etc.}
    * observations (points) geodataframe or path {.shp, .gpkg+layer, etc.}
  * Preprocess
    * remove non-articulation points from lines data (degree-2 nodes) (see `momepy` [here](http://docs.momepy.org/en/stable/generated/momepy.remove_false_nodes.html#momepy.remove_false_nodes) and `snkit` [here](https://snkit.readthedocs.io/en/latest/_modules/snkit/network.html#merge_edges))
    * allocate observations to line segments...
      * actual vs. abstract
        * if observations are ***actual*** (fire station) generate single connector to nearest location along nearest segment
        * if observations are ***abstract*** (census block centroid) generate *n* connector(s) to nearest *n* endpoints
      * In both actual and abstract scenarios the observations become nodes in the network and connectors become edges. This allows for using dijkstra to create cost matrices between only observations in the network (which is currently not the case in `spaghetti`), and will allow for multi-source dijkstra (see [374](https://github.com/pysal/spaghetti/issues/374)) and network Voronoi diagrams (see [292](https://github.com/pysal/spaghetti/issues/292))
      * This also means the degree-2 nodes ***can*** exist in the network/graph when the nearest location along the network is a degree-1 node (where the connector edge has to be retained and labeled a special network segment).
   * Create Network Topology
     * store as an object with `nodes` and `edges` attributes as geodataframes?
     * contiguity from PySAL W?
     * ...
  * Generate Observation-Observation cost matrices
  * Perform Network Analysis
  * etc...



