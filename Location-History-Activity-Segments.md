# Viewing Location Activity Segments in QGIS

Viewing the Location Activity Segments (Lines) created by Excavator in QGIS is quite straightforward, especially since a `Well Known Text (WKT)` LINESTRING has been created and saved into the Segments table. The following steps are done to accomplish this: 


* Open the created SQLite database, in this case `ichnion.db`, into QGIS using the default file browser and choose the `google_location_activitysegment` table.

* Once the table has been loaded, open the Processing Toolbox and choose `Vector Geometry` then `Geometry By Expression`.
 
<img width="1306" alt="Screenshot 2023-12-28 at 13 41 27" src="https://github.com/ichnion/excavator-j/assets/68265868/36f636ac-565f-4486-bfb6-2cf1ffb7df1b">


* In the dialog box, set the `Output geometry type` to `Line`, and set the `Geometry expression` to `geom_to_wkt(wkt)`. Finally, press the Run button to create the temporary Line layer.

<img width="800" alt="Screenshot 2023-12-28 at 13 46 48" src="https://github.com/ichnion/excavator-j/assets/68265868/b9ba71e5-21f9-4fa5-a81a-a1eb82ec017d">


* By this time, the line layer is displayed in the map and can be styled and queried just like any QGIS map layer.

<img width="1306" alt="Screenshot 2023-12-28 at 13 54 59" src="https://github.com/ichnion/excavator-j/assets/68265868/3bf76937-9d75-4708-ae25-00a758a4c83b">


