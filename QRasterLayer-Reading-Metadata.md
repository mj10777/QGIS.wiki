## QRasterLayer: Reading Metadata

[<-- Main 'Table of content'](Home#table_of_content) 

---

**Topics**
<a name="topics"/>

[Concept](#concept)

[Classes](#classes)

---
<a name="concept"/>

### Concept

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
   * QgsVectorDataProvider

   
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
2017-04-08: Mark Johnson, Berlin Germany

---