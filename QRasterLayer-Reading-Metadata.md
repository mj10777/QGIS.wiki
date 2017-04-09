## QRasterLayer: Reading Metadata

[<-- Main 'Table of content'](Home#table_of_content) 

---

**Topics**
<a name="topics"/>

[Concept](#concept)

[Classes](#classes)

[need for a 'Copyright' field](#copyright)

---
<a name="concept"/>

### Concept

At present the collection and displaying of metadata concentrates on 
* displaying the data in a Html-format for the use in the Layers Panel Description area

The need, I believe exists, to also store the original METADATA
* so that read and reused when needed
   * without having to parse out the html returned from QMapLayer.metadata() function

Also, at present, not many of the DataProvider actually retrieve the MetaData
* possibly only Wms
   * **TIFFTAG** from Geo-Tiffs are not retrieved

---
<a name="classes"/>

### Classes

* QgsMapLayer
  * QRasterLayer
  * QVectorLayer
     * dataProvider()

MetaData-Functions
<pre>
title()
setTitle()
abstract()
setAbstract()
// returns collection of Metadata from dataProvider in a html format
metadata()
</pre>

---

* QgsDataProvider
   * QgsRasterDataProvider
      * QgsGdalProvider
         * can have more than name, description and keywords [metadata function extra data]
      * QgsAmsProvider
      * QgsGrassRasterProvider
      * QgsWcsProvider
      * QgsWmsProvider
         * only name, description and keywords [metadata function retrieves only image specific data]
   * QgsVectorDataProvider
      * QgsOgrProvider
      * QgsAfsProvider
         * only name and description [no implemented metadata function]
      * QgsDb2Provider
      * QgsDelimitedTextProvider
      * QgsGPXProvider
      * QgsGrassProvider
      * QgsMemoryProvider
      * QgsMssqlProvider
      * QgsOracleProvider
      * QgsPostgresProvider
      * QgsSpatiaLiteProvider
      * QgsVirtualLayerProvider
      * QgsWFSProvider

   
<pre>
    /**
     * Properties are used to pass custom configuration options into data providers.
     * This enum defines a list of custom properties which can be used on different
     * providers. It depends on the provider, which properties are supported.
     * In addition to these default properties, providers can add their custom properties
     * starting from CustomData.
     */
    enum ProviderProperty
    {
      EvaluateDefaultValues,       //!< Evaluate default values on provider side when calling QgsVectorDataProvider::defaultValue( int index ) rather than on commit.
      CustomData   = 3000          //!< Custom properties for 3rd party providers or very provider-specific properties which are not expected to be of interest for other providers can be added starting from this value up.
    };
...
QMap< int, QVariant > mProviderProperties;
</pre>

---
<a name="copyright"/>

From [Overhaul Metadata Management In QGIS #91 : Message from 2017-04-08](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/91)

What thoughts are being made to add a 'Copyright' field 
*  that Acknowledge the copyright and the source of the data

to the Layers Panel Description area?

This is often a requirement for the use of OpenData sources, such as:

https://www.ordnancesurvey.co.uk/opendata/licensing.html
`Acknowledge the copyright and the source of the data by including the following attribution statement: ‘Contains Ordnance Survey data © Crown copyright and database right 2013’.`

When geo-referencing an image from such a source, I add a 
* **TIFFTAG_COPYRIGHT** to the original image

which is then taken over when geo-referencing the image with gdal, being one of the tags supported by Geo-Tiffs:

http://www.gdal.org/frmt_gtiff.html
* look for 'Metadata'

---
For the RasterLite2 project, Alessandro Furieri (Sandro) and I discussed this matter and the final decision was to add a copyright and licence fields, together with the existing title and abstract fields for both
* raster and vector data

to the metadata tables.

The next spatialite version will create a **data_licenses** table and fill it with a list of common licenses for all new Databases.

The idea being, in this way, to **avoid** any legal hassle by offering a means to store and for views to display the information as needed or required.

So when a Geo-Tiff is being imported, when the following TIFFTAGs are found:
* **TIFFTAG_DOCUMENTNAME** as **Title**
* **TIFFTAG_IMAGEDESCRIPTION** as **Abstract**
* **TIFFTAG_COPYRIGHT** as **copyright**
* **TIFFTAG_GDAL_NODATA** as **nodata**

they will be taken over.

---
After reading this and the other concepts, I was surprised to see that this aspect was not included.
It seems that even the 'Dublin Core' and 'ISO 19115' also do not deal with this

In the case of  'Dublin Core', it seems to even have been removed:
http://dublincore.org/workshops/dc1/report.shtml
`As a result of the restricted focus of the workshop, certain issues required for a complete description of DLOs, such as cost, archival status and copyright information, were eliminated from the scope of the discussion.`

But for QGIS, I would say,  it would be wise to also to **avoid** any legal hassle by adding a copyright field to to Layers Panel Description area and the metadata concept.


---
2017-04-08: Mark Johnson, Berlin Germany

---