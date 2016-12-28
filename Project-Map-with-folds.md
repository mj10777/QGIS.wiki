#### Project with Folds 

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'QGIS-Enhancement:-Georeferencer'] (https://github.com/mj10777/QGIS/wiki/QGIS-Enhancement:-Georeferencer)


---

* all images as seen in Georeferencer

Another project used during the development contains
* 1 Raster with Folds
   * contains 36 areas between the folds that needed to be extracted
      * ![Project Overview Folds-Map with Cutline](images/qgis.georeferencer.project_folds_overview.png)
   * an intersection area
      * ![Project Overview Folds-Map with Cutline](images/qgis.georeferencer.project_folds_area.png)
   * an closer view of the intersection area
      * ![Project Overview Folds-Map with Cutline](images/qgis.georeferencer.project_folds_closeup.png)

These 'cutlines' have been added to the Georeferencer
* the goal is, with the help of gdal, to extract the portion(s) of the raster without the folds

 ![Project Overview Folds-Map with Cutline](images/1811.Stadtbezirke_von_Berlin.5800.B2.area.png)  

These 'cutlines' ares stored in a TABLE called **create_mercator_polygons** 
* with a srid defined as **-1** (**Undefined - Cartesian**) 

```bash
`SRID=-1;POLYGON((1344.22709605395 -2210.74733930059,2681.815063826046 -2207.956858671117,2679.44121427365 -3115.595535630189,2682.384324842295 -4419.312057717847,1331.534463339523 -4415.706742714637,1340.016895216611 -2469.142965716317,1344.22709605395 -2210.74733930059))
```

Creating a csv file that looks like this:
```bash
id;WKT
`6;"POLYGON((1344.22709605395 -2210.74733930059,2681.815063826046 -2207.956858671117,2679.44121427365 -3115.595535630189,2682.384324842295 -4419.312057717847,1331.534463339523 -4415.706742714637,1340.016895216611 -2469.142965716317,1344.22709605395 -2210.74733930059))"
```

A gdalwarp command can be run, pretending that it is srid=3395 (WGS 84 / World Mercator)
```bash
gdalwarp -s_srs epsg:3395 -t_srs epsg:3395 -overwrite -crop_to_cutline -cutline 1811.Stadtbezirke_von_Berlin.Parts/csv/1811.Stadtbezirke_von_Berlin.5800.B2.csv 1811.Stadtbezirke_von_Berlin.5800.tif 1811.Stadtbezirke_von_Berlin.Parts/1811.Stadtbezirke_von_Berlin.5800.B2.tif
```

Afterwhich the georeference information is removed:

```bash
gdal_edit.py -unsetgt 1811.Stadtbezirke_von_Berlin.Parts/1811.Stadtbezirke_von_Berlin.5800.B2.tif
```

The resulting image looks like this:
* since these folds are rarely straight, portions of the folds are contained in the cutout image
   * but are transparent (--> upper left corner)
 ![Project Overview Folds-Map with Cutline](images/1811.Stadtbezirke_von_Berlin.5800.B2.png)

The geoferencer can therefore create a gdal script (as it does now) to automate this process
* one difference being that instead of creating a csv file as shown above
   * it could query the geometry in **create_mercator_polygons** directly

The Database, in this case, could contain all needed information for the 36 files.

***

```sql
UPDATE 'create_mercator_polygons' SET cutline_polygon=
( -- Update all of the Pixel-based Polygons to Polygons of the Srid using the Polynomial Coefficients of the Gcp-Points
 SELECT
  GCP_Transform
  (
   mercator_polygon,
   g_geometry.matrix,
   (SELECT srid FROM gcp_coverages WHERE (create_mercator_polygons.id_gcp_coverage=gcp_coverages.id_gcp_coverage))
  ) AS result_polygon
 FROM
 (
  SELECT
   gcp_compute AS matrix
  FROM
   gcp_compute
  WHERE
  (
   (gcp_compute.id_gcp_coverage = create_mercator_polygons.id_gcp_coverage) AND
   (id_order = 0) AND
   (srid=-1)
  )
 ) AS g_geometry
);
```

---

2016-12-28: Mark Johnson, Berlin Germany

---