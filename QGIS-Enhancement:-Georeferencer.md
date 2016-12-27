# QGIS Enhancement: Georeferencer

**Date** 2016/12/27

**Author** Mark Johnson (@user)

**Contact** mj10777@googlemail

**maintainer** @user

**Version** QGIS 2.18

# Summary

Update of present georeferencer
* to resolve known problems
* incorporate a Spatialite based support
   * replacing exiting '.points' file
* use of existing **QgsVectorLayer** logic for the placment of Gcp-Points 

## Spatialite Gcp-Logic

TODO:

## Proposed Solution

Adapt present '.points' to a Spatialite version
* that can be read by OGR  and used by **QgsVectorLayer**

### Example(s)

TODO

### Affected Files

many of the present georeferencer files

## Performance Implications

should speed up the usages
* when > 200 Gcp-Points

## Further Considerations/Improvements

Preparation for a QGIS 3.0
* without direct '.points' support


## Backwards Compatibility

QGIS 2.*

## Issue Tracking ID(s)

*(optional)*

## Votes

(required)