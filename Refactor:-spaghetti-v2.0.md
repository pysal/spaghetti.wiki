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


### 2020-01-31 thoughts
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

