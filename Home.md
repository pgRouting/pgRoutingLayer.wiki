PgRouting Layer is a plugin for QGIS that serves as a GUI for [pgRouting](http://www.pgrouting.org/) - a popular routing solution for PostGIS databases.

Currently, it supports pgRouting's following functions.

# Supported functions

## pgRouting-2.x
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