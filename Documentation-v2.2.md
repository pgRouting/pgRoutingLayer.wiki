# General
* [pgRouting](http://pgrouting.org/) home page.
* [[ Supported functions | #pgroutinglayer-22-supported-functions]]

# pgRoutingLayer 2.2 Supported functions

For the following table.

* All pgRouting functions from version 2.0 only support **integer** on identifiers and **float8** on costs.
* Starting from 2.1 some functions are able to use ANY-INTEGER for identifiers and ANY-NUMERICAL for costs, indicated with **ANY**.
* Some new functionality have one/many to one/many options like pgr_dijkstra. Indicated with **many**
* Some functionality has being deprecated, indicated with **dep**
* For this plug-in pgr_alphashape is based on the results of pgr_drivingDistance with one starting point
* The plug-in adjusts automatically to the signature of the pgRouting version installed in the connected database.
* the table includes the status if used with 2.2


| function | manual | 2.0 | 2.1 | 2.2
| ----------| ------ | -----| -----| ----|
| pgr_alphaShape | [pgr_alphaShape](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_alphashape) | int | ANY  | ANY 
| pgr_astar | [pgr_astar](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_astar)| int | int | int 
| pgr_bdAstar| [pgr_bdastar](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_bdastar) | int | int | int 
| pgr_bdDijkstra| [pgr_bddijkstra](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_bddijkstra) | int | int | int 
| pgr_dijkstra | [pgr_dijkstra](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_dijkstra) | int/one | ANY/many  | ANY/many 
| pgr_drivingDistance| [pgr_drivingdistance](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_drivingdistance) | int/one | ANY/many  | ANY/many 
| pgr_kDijkstra(Cost)| [pgr_kDijkstra(Cost)](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_kdijkstracost) | int | int | dep int
| pgr_kDijkstra(Path)| [pgr_kDijkstra(Path)](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_kdijkstrapath) | int | int | dep int -> pgr_dijkstra
| pgr_ksp| [pgr_ksp](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_ksp) | int | ANY  | ANY 
| pgr_trsp(Node)| [pgr_trsp(Node)](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_trspnode) | int | int | int 
| pgr_trsp(Edge)| [pgr_trsp(Edge)](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_trspedge) | int | int | int 
| pgr_trsp(via edges)| [pgr_trsp(via edges)](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_trspvia-edges) | -- | int | int 
| pgr_trsp(via vertex)| [pgr_trsp(via vertex)](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_trspvia-vertex) | -- | int | int 
| pgr_tspe(Euclidean-distances) | [pgr_tsp(Euclidean distances)](https://github.com/pgRouting/pgRoutingLayer/wiki/pgRoutingLayers-for-2.1#pgr_tspeuclidean-distances) | int | int | int 




* For naming:
  * < U|D >:
    - U = Undirected
    - D = Directed
  * < bbox > = xMin yMin, xMax yMax
  * M = when Export Merged button is used

* Information about the pgr-v2.2 is also included

# pgr_alphaShape

* Uses BBOX of the QGIS canvas to limit the edges in the query
* The alpha shape is based on the results of ``pgr_drivingDistance``:
  * *pgr-v2.0*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
  * *pgr-v2.1* & *pgr-v2.2*: ``pgr_drivingDistance`` for one starting vertex is used.
* Buttons:
  * *Preview*: Draws in the canvas the area of the alpha shape
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a new layer containing the multi polygon geometry named:
```
      (< U|D >) alphashape: <source_id> dd = <value> BBOX(< bbox >)
```
  
# pgr_astar

* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2* & *pgr-v2.3*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path.
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer
  * *Export Merged*: Creates a *one row per path* multiline geometry layer. Only one row is generated
* Layer name:
```
      (< M >< U|D >) astar: < source_id >  to < target_id>  BBOX(< bbox >)
```

Example: **pgr_astar** from 2 to 3 on Undirected graph:

pgRouting versions | graph | note
------------------- | --------- | --------
v2.0 v2.1 v2.2 | <img src="https://cloud.githubusercontent.com/assets/5035290/18722838/d1ef2be6-7ffb-11e6-8d5c-d226f4e58d28.png"  height="150"> | pgr_astar has a bug
v2.3 | <img src="https://cloud.githubusercontent.com/assets/5035290/18722841/d4cd82ea-7ffb-11e6-8a1d-6dfc9330a406.png"  height="150"> | pgr_astar bug is fixed



# pgr_bdAstar
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer
  * *Export Merged*: Creates a *one row per path* multiline geometry layer. Only one row is generated
* Layer name:
```
      (< M >< U|D >) bdAstar: < source_id >  to < target_id>  BBOX(< bbox >)
```


# pgr_bdDijkstra
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer
  * *Export Merged*: Creates a *one row per path* multiline geometry layer. Only one row is generated
* Layer name:
```
      (< M >< U|D >) bdDijkstra: < source_id >  to < target_id>  BBOX(< bbox >)
```


# pgr_dijkstra
* Uses BBOX of the QGIS canvas to limit the resulting path(s)
* *pgr-v2.0*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``; single source & target.
, *pgr-v2.1* & *pgr-v2.2*: Multiple source & target
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer
  * *Export Merged*: Creates a *one row per path* multiline geometry layer. As many rows as needed.
* Layer name:
```
      (< M >< U|D >) dijkstra: < source_ids > to < target_ids> BBOX(< bbox >)
```

The export button results

![d dijkstra 2 3 to 2 3 11 bbox -0 3 -0 12 4 3 4 12](https://cloud.githubusercontent.com/assets/5035290/14548649/6ae8184a-027e-11e6-9b86-7b1c3aafdf4c.jpg)

The export merge results

![md dijkstra 2 3 to 2 3 11 bbox -0 3 -0 12 4 3 4 12](https://cloud.githubusercontent.com/assets/5035290/14548650/6b07d810-027e-11e6-88f3-cccfc9007f09.jpg)


# pgr_drivingDistance
* *pgr-v2.0*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``; single source
, *pgr-v2.1* & *pgr-v2.2*: Multiple source
* Buttons:
  * *Preview*: Draws in the canvas points within the driving distance
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per point* point geometry layer
  * *Export Merged*: Creates a *one row per edge* line geometry layer
* Layer name:
```
      (< M >< U|D >) drivingDistance: < source_ids > dd = < value > BBOX(< bbox >)
```

# pgr_kDijkstra(Cost)
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1*, *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* *pgr-v2.2*: Function is being *deprecated* in favour of ``pgr_dijkstraCost`` which is not yet implemented in this plugin.
* Buttons:
  * *Preview*: Draws in the canvas a straight line from the start_vid and a label with the cost information at the target_vid.
  * *Clear Preview*: Removes from the canvas the objects generated with *Preview*


# pgr_kDijkstra(Path)
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer
  * *Export Merged*: Creates a *one row per path* multiline geometry layer. As many rows as needed
* Layer name:
```
      (< M >< U|D >) kDijkstra: < source_id > to [tarjets_ids]  BBOX(< bbox >)
```

# pgr_ksp
* *pgr-v2.0*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``; single source
, *pgr-v2.1* & *pgr-v2.2*: Multiple source
* Buttons:
  * *Preview*: Draws in the canvas points within the driving distance
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per point* point geometry layer
  * *Export Merged*:  Creates a *one row per path* multiline geometry layer. As many rows as needed
* Layer name:
```
      (< M >< U|D >) drivingDistance: < source_ids > K = < value > BBOX(< bbox >)
```

# pgr_trsp(Node)
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer
  * *Export Merged*: Creates a *one row per path* multiline geometry layer. One row is generated.
* Layer name:
```
      (< M >< U|D >) trsp(Node): < source_id > to < tarjets_id >  BBOX(< bbox >)
```

# pgr_trsp(Edge)
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer
  * *Export Merged*: Creates a *one row per path* multiline geometry layer. One row is generated.
* Layer name:
```
      (< M >< U|D >) trsp(Node): < source_id > to < tarjets_id >  BBOX(< bbox >)
```

# pgr_trsp(via edges)
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer.
  * *Export Merged*: Creates a *one row* line geometry layer. One row is generated.

LIMITATIONS

* *Export* and *Export Merged*:
  * Does not work on points that are on the same edge.

# pgr_trsp(via vertex)
* Uses BBOX of the QGIS canvas to limit the edges in the query
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type. Costs are converted to ``float8``
* Buttons:
  * *Preview*: Draws in the canvas the resulting path
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
  * *Export*: Creates a *one row per edge* line geometry layer.
  * *Export Merged*: Creates a *one row* line geometry layer. One row is generated.
* Layer name:
```
      (< M >< U|D >) trsp(via vertex): < source_id > to < tarjets_id >  BBOX(< bbox >)
```

# pgr_tsp(Euclidean distances)
* does not use BBOX
* *pgr-v2.0*, *pgr-v2.1* & *pgr-v2.2*: Identifiers are converted to ``int4`` type.
* Buttons:
  * *Preview*: Draws in the canvas the resulting path, and a label
  * *Clear Preview*: Removes from the canvas objects generated with *Preview*
