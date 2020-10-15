## Testing new cluster regions locally
1. Create desired cluster shape features in QGIS
1. Decided if you want to backed up database locally so you have a restore point
2. Save shapefile from QGIS into postgis as new table in import schema
   1. Drop temporary table if already exists for this database session
3. Copy new table to temporary table and prepare that data
4. Insert or check that region type exists
5. Delete existing region data if necessary
6. Insert regions, update centroids, insert zoom levels
7. Rebuild tree region data
8. Refresh materialized view


## Publishing shapes for test and production
After determining that cluster shape features work well locally, export the shape files and store them on github
1. Somehow we get the pgsql dump of our new shapefile
   1. File type is '??'
   2. CRS is EPSG:4326
2. Filename is going to be {descriptive_text}_zoom_levels_{zoom levels this is for}.pgsql
3. tar and gzip this file into an archive
   1. tar -cvzf {filename}.pgsql.tar.gz {filename}.pgsq
4. upload this file into github
   1. https://github.com/Greenstand/treetracker-gis
5. upload a tar.gz of the shapefile source itself

## Deploying shapes into a test and production
1. https://github.com/Greenstand/treetracker-database/blob/master/main/sql/update_region/update_regions.sh