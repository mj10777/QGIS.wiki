Loading a RasterLite2 Image from a Geo-Referenced File

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'QGIS-Enhancement:-Georeferencer'] (https://github.com/mj10777/QGIS/wiki/QGIS-Enhancement:-Georeferencer)


---

```sql
UPDATE 'create_mercator_polygons' SET cutline_polygon=
( -- Update all of the Pixel-based Polygons to Polygongs of the Srid using the Polynomial Coefficients of the Gcp-Points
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