# Viewing Location Points in QGIS

Viewing the Location Points created by Excavator in QGIS is quite straightforward. The following steps are 
done to accomplish this: 


* Open the created SQLite database, in this case `ichnion.db`, into QGIS using the default browser and choose
the `google_location_history` table (this is applicable to the `google_location_placevisit` and `google_location_activity` tables as well). 


* Once the table has been loaded, open the `Processing Toolbox` and choose `Vector Creation` then 
`Create points layer from table`.

<img width="1306" alt="Screenshot 2023-12-28 at 11 14 42" src="https://github.com/ichnion/excavator-j/assets/68265868/c59625d6-fc7e-4ba1-870d-197575c52fc3">


* In dialog box to create a point layer, set the `X` to `lng` and `Y` to `lat` fields off the table. Then press
`Run` to create the temporary point layer. 

<img width="800" alt="Screenshot 2023-12-28 at 11 15 47" src="https://github.com/ichnion/excavator-j/assets/68265868/d0551393-07ef-41ec-989f-7eb6bcac805b">


* By this time, the point layer is displayed in the map and can be styled and queried just like any QGIS map layer.

<img width="1306" alt="Screenshot 2023-12-28 at 11 48 05" src="https://github.com/ichnion/excavator-j/assets/68265868/33c01335-d091-40fd-94d5-d638e0398c24">





