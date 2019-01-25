This is intended to be a nearly comprehensive guide for how to download a new city's data from OpenStreetMap, transform it to be in the format we need for Project Sidewalk, and put it into a fresh database. It is a work in progress, and is only based off of my (Mikey's) experience creating the database for Newberg, OR thus far.

- Downloading data: We typically use https://extract.bbbike.org/ to download the data from OpenStreetMap. Just make a bounding box that encompasses the entire city (but try to make it as small as possible while still getting the whole city). You can see the boundaries of a city using lots of different tools, including Google Maps. An ESRI Shapefile works as an output format.
- Downloading data on city limits / neighborhoods
    - First try and find the data available for download on the city's website. This was super easy for DC, as they have a big open data initiative, but other places (especially smaller places like Newberg, OR) may not have that data readily available for download online. If you can't find it online, it is best to contact the city to ask for this information, because I can't imagine how they wouldn't have those files somewhere.
    - If you need to get in touch with the city, you can try and find the boundary data elsewhere on the internet in the meantime. This is the site I've used for this: https://wambachers-osm.website/boundaries/. I've found that the boundary data can also be out of date (can cross-reference with what the boundary looks like in Google Maps). If the boundary in this open dataset seems to match up with Google Maps exactly, I wouldn't worry so much about getting the exact data from the city government.
- Install QGIS (https://www.qgis.org/en/site/forusers/download.html)
- Importing a shapefile into QGIS: Go to Layer -> Add layer -> Add vector layer, and find the .shp file
- Make sure projection is EPSG:4326, WGS 84
    - Check the CRS (coordinate reference system) by going to the properties for each layer you add and checking the General tab
    - If the CRS is not EPSG:4326, WGS 84, exit the properties, right click on the layer and choose Save As... Pick the correct CRS there. This will tranform the shapefile and save a new version in the correct CRS.
- You may have to filter the data you get to only have the city boundary.
    - I will typically right-click on the layer to open the attribute table to search for an attribute to filter on.
    - Then right-click on the layer and go to Filter..., you should be able to write a simple filter there in SQL style (e.g., `"Boundary" = 'City Limit'`).
- Make sure you have a single-polygon not a multi-polygon:
    - You will want to fill in any holes using the Processing->Toolbox->Delete Holes tool.
    - Then you will want to convert the polygon from a multi-polygon to a single-polygon using the Processing->Toolbox->Multipart to Singleparts tool.
- If there is no neighborhood data, you may have to create "neighborhoods" yourself by splitting up the city manually
    - Install the digitizing tools plugin
    - Create a new line layer: Layer -> Create Layer -> New Shapefile Layer...
    - Make sure you can snap vertices of lines together: Settings -> Snapping Options -> snap to vertex & tolerance at ~0.001
    - If you are creating `n` "neighborhoods", you probably want `n - 1` multilinestrings. The best way to describe how to create the lines is to show:
        - First, toggle editing, then click on "Add Feature"
        - Each time you add a new multiline, make sure to snap to the nodes from the other multilines you already drew
        ![](images/line1.png)
        ![](images/line2.png)
        ![](images/line3.png)
        ![](images/line4.png)
    - Now you want to split the city based on those lines. For each of the `n - 1` lines you created:
        - Select one of the lines (maybe there is a better way to select one, but I've been using the attribute table to do it).
        - Select the chunk of the city that still needs to be split further.
        - Toggle the polygon for editing and use the "Split selected features with selected line from another layer" in the new digitizing tools toolbar
        - The city polygon should now be split along that that multiline, as seen below:
        ![](images/first-region-split.png)
- Create a new unique index for the regions
    - Go to the properties for the region layer -> Fields -> Field Calculator
    - Give the output field a name like region_id, choose row number to output and click Ok.
    ![](images/field-calculator-street.png)
- Import the street data: If it is in shapefile format, you should be able to just import the roads.shp file. If it is in the OSM format, you should be able to select just the "lines" (shouldn't need the multilinestrings).
- Filtering the streets
    - In QGIS, right click on the polylines layer and click on "Filter"
    - Add the line `"type" IN ('trunk', 'primary', 'secondary', 'tertiary', 'residential')`
    - NOTE if you downloaded data in another format, the attribute might be called "highway" instead of "type".
- Split lines along intersections
    - Processing -> Toolbox -> QGIS geoalgorithms -> Vector overlay tools -> Split lines with lines (use roads for input and split layers)
- Filter within city limits
    - Go to Vector -> Geoprocessing tools -> Intersection
    - Input layer should be the newly split roads, intersect layer the city boundary polygon
    - [intersect-polygon.png]
- Make sure you have single-linestrings not multi-linestrings: Use the Processing->Toolbox->Multipart to Singleparts tool.
- **TODO** Split lines based on their length (no longer than 500ft?)
    - Processing -> Toolbox -> v.split.length
- Create a new unique index for the streets
    - Go to the properties for the streets layer -> Fields -> Field Calculator
    - Give the output field a name like road_id, choose row number to output and click Ok.
- Get the endpoints of the newly split streets
    - Install the "Locate points along lines" plugin
    - Use the plugin with the input layer roads as the input layer, a large interval, checking "keep attributes" and "Add endpoints"
- Create a new unique index for the nodes in the same way as for the streets
- Add the latitude and longitude to the endpoints of the streets
    - Go to Vector -> Geometry Tools -> Export/Add Geometry Columns (they will be added as attributes called 'xcoord' and 'ycoord')
- **TODO** set  up a database for the data to go in
    - create a database dump with just the structure of the sidewalk database (keep it in plain SQL). You can do this using Valentina Studio by right-clicking on the "sidewalk" schema and clicking "Create Dump". Make sure to _not_ check the "Include CREATE DATABASE statement" box.
    - [valentina-dump-structure.png]
    - create a dump of the records of the following tables: label_type, mission_type, play_evolutions, region_type, role, survey_category_option, survey_option, survey_question, tag, teaser (maybe?). You can do this by right-clicking on a table in Valentina Studio and clicking "Create Dump". You will then be able to choose which tables to dump. Make sure to only dump the records, not the structure.
    - [valentina-dump-tables-1.png]
    - [valentina-dump-tables-2.png]
    - NOTE the tables you need to save records of may change between deployments; you should be looking to save things that aren't changed while the system is live (label_type, for example)
    - Now restore a new empty database from these two dumps you made
        - In your VM, run
        ```
        createdb -T template0 sidewalk-<new-city-name>
        psql sidewalk-<new-city-name>
        CREATE EXTENSION postgis;
        \q
        ```
        - Then in Valentina Studio, you should be able to right-click on the "sidewalk-<new-city-name>" schema and click "Load Dump". Start with the dump of the structure. The only errors you get should be about unrecognized configuration parameters, and those errors are not important. You can then do the same thing for the dump with the tables. Now you have an empty database ready!
    - **TODO** can we get rid of the region_type table?
- **TODO** put the data in the database
    - Connect your database to QGIS by going to Layer -> Add Layer -> Add PostGISLayers...
    - [qgis-new-postgis-connection.png]
    - Go to Database -> DB Manager -> DB Manager -> PostGIS -> your database
    - Click on Import vector layer, choose the layer with your nodes, put it in the "sidewalk" schema, call it qgis_node, fill in the Primary key w/ the unique key you made, make sure to check "Create single-part geometries instead of multi-part"
    - Click on Import vector layer, choose the layer with your roads, put it in the "sidewalk" schema, call it qgis_road, fill in the Primary key w/ the unique key you made. Make sure to check the box to make them single-part.
    - Click on Import vector layer, choose the layer with your polygons, put it in the "sidewalk" schema, call it qgis_region, fill in the Primary key w/ the unique key you made. Make sure to check the box to make them single-part.

### Getting the database tables filled correctly

Now we take the data that we put into the database and reformat it and put it into the correct tables so that we can actually run Project Sidewalk using this database. This is all in the form of SQL queries.

* Fill in the `street_edge` table using the `qgis_road` and `qgis_node` tables.
    ```
    INSERT INTO sidewalk.street_edge (street_edge_id, geom, x1, y1, x2, y2, way_type, deleted, timestamp)
        SELECT min_max_road.road_id, min_max_road.geom,
               n1.xcoord, n1.ycoord, n2.xcoord, n2.ycoord,
               min_max_road.type, FALSE, now()
        FROM (
            SELECT qgis_road.road_id, qgis_road.geom, qgis_road.type,
                   MAX(node_id) AS max_node_id, MIN(node_id) AS min_node_id
            FROM qgis_road
            INNER JOIN qgis_node ON qgis_road.road_id = qgis_node.road_id
            GROUP BY qgis_road.road_id
        ) "min_max_road"
        INNER JOIN qgis_node n1 ON min_max_road.max_node_id = n1.node_id
        INNER JOIN qgis_node n2 ON min_max_road.min_node_id = n2.node_id
    ```
* Fill in the `osm_way_street_edge` table to link streets to their original OSM ways.
    ```
    INSERT INTO osm_way_street_edge (osm_way_id, street_edge_id)
        SELECT osm_id, road_id FROM qgis_road
    ```
* Add the tutorial street edge from DC into the database. _NOTE_ you may have to choose a different `street_edge_id` if there are more than 15250 streets in your city. Then it will need to be parameterized by city.
    ```
    INSERT INTO street_edge(street_edge_id, geom, x1, y1, x2, y2, way_type, deleted, timestamp)
        SELECT MAX(street_edge_id) + 1, '0102000020E6100000040000007C9E3F6D544453C00A2E56D460784340ECF7C43A554453C02B685A6265784340F29A5775564453C0C4D2C08F6A784340F73DEAAF574453C0B0CBF09F6E784340', -77.067653, 38.940455, -77.067852, 38.940876, 'tertiary', FALSE, '2015-11-17 04:20:19.46+00'
        FROM street_edge
    ```
* Initialize the `street_edge_priority` table
    ```
    INSERT INTO street_edge_priority (street_edge_id, priority)
        SELECT street_edge_id, 1
        FROM street_edge
        WHERE deleted = FALSE;
    ```
* Fill in the `region` table using the `qgis_region` table. _NOTE_ fill in the `data_source` column in a way that seems appropriate. The `description` column also may need to be modified in some way.
    ```
    INSERT INTO region (region_id, region_type_id, data_source, description, geom, deleted)
        SELECT region_id, 2, 'Keith.McKinnon@newbergoregon.gov', boundary, geom, FALSE
        FROM qgis_region;
    ```
* Add the neighborhood names into the `region_property` table. I first added the entries with the query below, then manually edited the `value` column to contain the correct neighborhood names. A better method should be found for larger cities where you don't have to manually create the neighborhoods.
    ```
    INSERT INTO region_property(region_id, key, value)
        SELECT region_id, 'Neighborhood Name', 'Newberg'
        FROM qgis_region;
    ```
* Fill in the `street_edge_region` table.
    * First fill in the streets for the new city
        ```
        INSERT INTO street_edge_region (street_edge_id, region_id)
            SELECT road_id, region_id
            FROM qgis_road;
        ```
    * Then fill in the tutorial street with an arbitrary `region_id`. This is a hack that probably needs to be updated somehow.
        ```
        INSERT INTO street_edge_region (street_edge_id, region_id)
            SELECT 15250, 1;
        ```