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



