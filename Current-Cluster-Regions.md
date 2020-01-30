**Zoom Level 2 and 3**

[[images/zoom-level-2.png]]

**Zoom Level 4 and 5**

[[images/zoom-level-4.png]]

**Zoom Level 6 and 7**

[[images/zoom-level-6-africa.png]]
[[images/zoom-level-6-tanzania.png]]


**SQL**

Altering the zoom level in this query gives the type_id that can be used to filter regions when visualizing in QGIS

select distinct type_id from region where id in (select region_id from region_zoom where zoom_level = 4);