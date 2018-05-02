# QGIS Enhancement: Georeferencer

**Date** 2018/05/02

**Author** Mark Johnson (@user)

**Contact** mj10777@googlemail

**maintainer** @user

**Version** QGIS 3.00

# Summary

Update of present Georeferencer
* to resolve known problems
* incorporate a Spatialite based support
   * replacing existing '.points' file
* use of existing **QgsVectorLayer** logic for the placement of Gcp-Points 

## Known Issues

Loading, Adding and Deleting of Gcp-Points becomes very slow
* after 200-300 Gcp-Points

Interface for the creation, moving and deleting of Gcp-Points is different than the standard solution
* the same 'Look and Feel' should be used

Lack of default settings based on initial input
* Srid taken from present QGIS settings as default
* Output file names

***

## Spatialite Gcp-Logic

The Spatialite Sql-Api offers possibilities to simplify the process of creating new Gcp-Points
* when compiled with './configure --enable-gcp=yes'
   * and is based on  'GrassGis code GPLv2+'
* [Spatialite - Ground Control Points](https://www.gaia-gis.it/fossil/libspatialite/wiki?name=Ground+Control+Points)

The Spatialite Sql-command **HasGCP()** has been called to determine if the used Spatialite version supports GCP
* the Spatialite Gcp-Logic will only be used when this returns true during runtime

The Spatialite Gcp-Logic can be turned on/off as desired. When off, the present dialog to set points will be used.

The Spatialite Gcp-Logic will be used after about 3-4 points have been added (using the present dialog).
These points should be widely spaced and reliable/accurate. When a new pixel-point is added, it will compare all the existing pixel/map-points and calculate where the new map-point should be and add it.

In this sample, the map contains 32 points (20 are the 400 meter grid points, the rest are edges).
One street side does not quite match the next map, so a gcp-point will be added to correct this error. 

The left portion of the image shows the new pixel-point that has been added.
The right portion shows the map-point that Spatialite Gcp-Logic has added
* the main QGIS canvas will move to the added map-point

As you can see, it has been placed exactly where it should (not) be, do to some image error.
All that needs to be done to the correct the map-point (shown right of the map-point).
In most cases, it is a matter of adjustment of a few pixels.

  * ![Project Overview Map](images/qgis.georeferencer.spatialite_gcp.png)

(Unfortunately, this 'correction' causes more problems that it resolves, so I removed the point)

If the used Spatialite has been compiled with Gcp-Logic, this logic will, as default, be used. If the Gcp-Logic fails (not enough points), or has been turned off, then the present dialog will always be shown to add the map-point.

It is also possible to add a map-point, which will create the pixel-point.
* this is what happens when gcp-master points are imported


***


## Proposed Solution

Adapt present '.points' text file to a Spatialite Database
* that can be read by OGR and used by **QgsVectorLayer**

Create a gdal script, with cutline Polygons, to extract portions of the ungeorefenced image

Create 'helper' cutline tables for POINTs, LINESTRINGs and POLYGONs as part of the project

Load an extra Gcp-Master Database that can import 'Well-Known-Points'
* and together with the Spatialite-Gcp logic calculate the pixel position in the ungeorefenced image.

### Example(s)
#### Project containg many different Maps of a Series
* all images as seen in QGIS

One project used during the development contains
* 1 Overview Map
  * ![Project Overview Map](images/qgis.georeferencer.raster_straube_gcp.png)

Project with cutlines:
  * ![Project Overview Map with Cutline](images/qgis.georeferencer.project_straube_cutlines.png)

* 49 single maps that belong to a series
  * ![Project Single Map](images/qgis.georeferencer.map_gcp_without_cutline.png)

* Load one of the 49 single maps in the project
   ![Project Overview Map](images/qgis.georeferencer.gcp_coverages_list.png)
  * to open a project (database), use the 'Open Gcp-Database' menu (the above list will then be shown)
  * to add a new map to a project, simply use the 'Load Raster' menu
     * if a project has not been opened and the database was not found in that directory
        * a project (database) will be created using the SRIF of the main QGIS canvas
  * the absolute path to each the rasters will be stored in the database, so the database can later be moved elsewhere

Map with cutlines:
  * ![Project Single Map with Cutline](images/qgis.georeferencer.map_gcp_with_cutline.png)

Overview of Cutline geometries in QGIS
* which can be turned on and off as needed
* will be automatically loaded and removed with the start or end of the Georeferencer 
  * ![Project Single Map with Cutline](images/qgis.georeferencer.project_QgsLayerTreeGroup.png)


***

#### Project with Folds 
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

`SRID=-1;POLYGON((1344.22709605395 -2210.74733930059,2681.815063826046 -2207.956858671117,2679.44121427365 -3115.595535630189,2682.384324842295 -4419.312057717847,1331.534463339523 -4415.706742714637,1340.016895216611 -2469.142965716317,1344.22709605395 -2210.74733930059))`

Creating a csv file that looks like this:
<pre>
id;WKT
`6;"POLYGON((1344.22709605395 -2210.74733930059,2681.815063826046 -2207.956858671117,2679.44121427365 -3115.595535630189,2682.384324842295 -4419.312057717847,1331.534463339523 -4415.706742714637,1340.016895216611 -2469.142965716317,1344.22709605395 -2210.74733930059))"
</pre>

A gdalwarp command can be run, pretending that it is srid=3395 (WGS 84 / World Mercator)
`gdalwarp -s_srs epsg:3395 -t_srs epsg:3395 -overwrite -crop_to_cutline -cutline 1811.Stadtbezirke_von_Berlin.Parts/csv/1811.Stadtbezirke_von_Berlin.5800.B2.csv 1811.Stadtbezirke_von_Berlin.5800.tif 1811.Stadtbezirke_von_Berlin.Parts/1811.Stadtbezirke_von_Berlin.5800.B2.tif`

Afterwhich the georeference information is removed:

`gdal_edit.py -unsetgt 1811.Stadtbezirke_von_Berlin.Parts/1811.Stadtbezirke_von_Berlin.5800.B2.tif
`

The resulting image looks like this:
* since these folds are rarely straight, portions of the folds are contained in the cutout image
   * but are transparent (--> upper left corner)
 ![Project Overview Folds-Map with Cutline](images/1811.Stadtbezirke_von_Berlin.5800.B2.png)

The geoferencer can therefore create a gdal script (as it does now) to automate this process
* one difference being that instead of creating a csv file as shown above
   * it could query the geometry in **create_mercator_polygons** directly

The Database, in this case, could contain all needed information for the 36 files.

The created script would extract the 36 images
* each of which would then have to be georeferenced

***

#### Project with using helper LINESTRINGs 
* all images as seen in QGIS

The georeferecer, when creating a project, will also create some helper Tables
* for POINTs, LINESTRINGs and POLYGONs
which are intended to help in the placement of the Gcp-Points

 ![Project Overview Folds-Map with Cutline](images/qgis.create_cutline_linestring.04.png)

A Gcp-Master Database (with 'Well-Known-Positions') can be loaded
* with one click, the Gcp-Master points that can be seen in QGIS
   * can be imported as a Gcp-Point, with the Spatialite-Gcp logic calculating the Pixel position
* The red circle (displaying an area of 2.5 meters around the point) shows the Gcp-Master-Point
* the green circle (displaying an area of 1.0 meters around the point) shows the Gcp-Point

With the **Meters as Scale** setting, these values can be changed as needed.

The Gcp-Master Database can also be used for updating existing (Map)-Points
* if the existing Gcp-Point is within the area of the Gcp-Master-Point (the red circle)
   * the value of the Gcp-Point would be updated with the value of the Gcp-Master-Point

In this way common Points, on different maps being georeferenced, can use the same value.

Another practical use for this project, that contains a 400 meter grid covering the 49 maps.
This series (from 1890-1920) used its own coordinate system (Soldner Rathausnetz) and was based on 'Soldner 18', with 0,0 based on the tower of the city hall. This is where the grid starts and the position there is correct.

  * ![Project Single Map](images/qgis.georeferencer.map_gcp_without_cutline.png)

Unfortunately, the grid itself was vertically/horizontally off by 0.173311 degrees, so the outer areas were off by over 10 meters. Here a sample of the (corrected) outer area, with the green stars showing the old position (off by 12.37 meters). The red overlayed map, a digital georefenced map of 2010, shows that the position is now correct.

 ![Project Overview Folds-Map with Cutline](images/qgis.georeferencer.grid_shift.png)

Since Spatialite offers functions for the creation of grids (ST_SquareGrid) and Rotation of Points (RotateCoordinates), the Gcp-Master Database could be rebuild with the shifted/rotated values.
After setting the area of the Gcp-Master-Point (the red circle) to a higher value, all of these points could be updated for all 49 Maps. 

 ![Project Overview Folds-Map with Cutline](images/qgis.create_cutline_linestring.05.png)

Also, since the outer (Map)-Points of each map are also used in the next Map, using this method insures that when combining the 49 Maps into 1 Map, the common points are exact. 

The image below shows the area around Point #17, where 4 maps have been combined. The green line is the corrected grid.

 ![Project Overview Folds-Map with Cutline](images/qgis.georeferencer.area_17.png)

Same area without the grid, but with the old position, which here is 5 meters off. 

 ![Project Overview Folds-Map with Cutline](images/qgis.georeferencer.area_17_grid_shift.png)

***

#### Pdf showing, in more detail, how to use the new functionality of the georeferencer  

[The original image, which can be viewed in wikimedia](https://commons.wikimedia.org/wiki/File:Schmettau_Plan_de_la_Ville_de_Berlin_1750.jpg) contains 4 plates.

* How, together with gdal, to extract the 4 portions of the ungeoreferenced image
* Loading the created 4 images into a project
* How, with help of a Gcp-Master Database and the Spatialite Gcp-Logic, the needed gcp points can be swiftly created  

   * [[`Download link of the Pdf showing usage for a Folds project [5.5 MB]'|https://raw.github.com/mj10777/QGIS/wiki/QGIS-Enhancement%3A-Georeferencer/pdf/qgis.1750.Berlin_Plan_de_la_ville_Schmettau.pdf ]]

***

### Affected Files

many of the present georeferencer files

## Performance Implications

The loading and usage is notably swifter
* when > 200 Gcp-Points: the present georefencer became very sluggish
* this no longer happens since normal vector layers are being used

## Further Considerations/Improvements

Prepared for a QGIS 3.0
* without direct '.points' support

The Spatialite Provider must be used 
* since the designed Database TABLE contains 2 geometry fields, which the QgsOgrProvider (as of January 2018) does not support


## Backwards Compatibility

Due to the API changes in QGIS 3, QGIS 2.* cannot be supported

## Issue Tracking ID(s)

TABLEs with more than 1 Geometry
* [Gdal 2.*](https://issues.qgis.org/issues/12479)


