PgRouting Layer is a plugin for QGIS that serves as a GUI for [pgRouting](http://www.pgrouting.org/) - a popular routing solution for PostGIS databases.

Currently, it supports pgRouting's following functions.

# pgRoutingLayer for 2.1 Supported functions **WORK IN PROGRESS**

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
| pgr_alphashape | [pgr_alphashape](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | ANY  | ANY 
| pgr_astar | [pgr_astar](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar)| int | int | int 
| pgr_bdAstar| [pgr_bdAstar](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | int | int 
| pgr_bdDijkstra| [pgr_bdDijkstra](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | int | int 
| pgr_dijkstra | [pgr_dijkstra](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int/one | ANY/many  | ANY/many 
| pgr_drivingDistance| [pgr_drivingDistance](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int/one | ANY/many  | ANY/many 
| pgr_kDijkstra(Cost)| [pgr_kDijkstra(Cost)](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | int | dep int
| pgr_kDijkstra(Path)| [pgr_kDijkstra(Path)](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | int | dep int -> pgr_dijkstra
| pgr_ksp| [pgr_ksp](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | ANY  | ANY 
| pgr_trsp(Node)| [pgr_trsp(Node)](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | int | int 
| pgr_trsp(Edge)| [pgr_trsp(Edge)](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | int | int 
| pgr_trsp(via edges)| [pgr_trsp(via edges)](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | -- | int | int 
| pgr_trsp(via vertex)| [pgr_trsp(via vertex)](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | -- | int | int 
| pgr_tsp(Euclidean distances) | [pgr_tsp(Euclidean distances)](https://github.com/pgRouting/pgRoutingLayer/wiki/Manual-for-pgRoutingLayers-Qgis-plug-in#pgr_astar) | int | int | int 



# pgRoutingLayer for 2.0 Supported functions

## pgRouting-2.0
<table>
<tr><th>module</th><th>function</th><th>runnable</th><th>exportable</th>
<tr><td rowspan="8">(lib)routing.*</td><td>pgr_dijkstra</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_astar</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_trsp(Node)</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_trsp(Edge)</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_apspJohnson</td><td>no</td><td>-</td></tr>
<tr><td>pgr_apspWarshall</td><td>no</td><td>-</td></tr>
<tr><td>pgr_kDijkstra(Cost)</td><td>yes</td><td>no</td></tr>
<tr><td>pgr_kDijkstra(Path)</td><td>yes</td><td>yes</td></tr>
<tr><td rowspan="2">(lib)routing_dd.*</td><td>pgr_drivingDistance</td><td>yes</td><td>no</td></tr>
<tr><td>pgr_alphashape</td><td>yes</td><td>no</td></tr>
<tr><td rowspan="2">(lib)routing_tsp.*</td><td>pgr_tsp(Euclidean distances)</td><td>yes</td><td>no</td></tr>
<tr><td>pgr_tsp(Distance matrix)</td><td>no</td><td>-</td></tr></tr>
<tr><td rowspan="2">(lib)routing_bd.*</td><td>pgr_bdDijkstra</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_bdAstar</td><td>yes</td><td>yes</td></tr></tr>
<tr><td>(lib)routing_ksp.*</td><td>pgr_ksp</td><td>yes</td><td>yes</td></tr>
</table>

# TODO
## For pull request
* ~~Add understandable comments.~~
* ~~Refactor code.~~
* ~~Create HTML manual.~~

## For future
* Add "Settings" Dialog which can edit following properties.
 * Search radius for picking node/edge.
 * Graphic items style(color, width .etc).
 * :
* Result table view. ("|vertex_id|edge_id|cost|", .etc)
* Time logging for comparing algorithms. (QGis >= 1.8.0)
* Add understandable comments.
* Refactor code.
* Create HTML manual.