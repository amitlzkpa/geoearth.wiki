# Steps

* Open a GeoJSON file.
* Describe structure and features of geojson.
* Make a GeoJSON in QGIS.
* Read a GeoJSON file with Javascript
* ThreeJS scene setup
* Draw line with the points
* Change the projection system
* Plot it on a sphere (add threejs sphere)
* Apply animation
* Few samples of projection system

---
---

## Open a GeoJSON file.

```
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [125.6, 10.1]
  },
  "properties": {
    "name": "Dinagat Islands"
  }
}
```

[Download sample](/samples/sample.geojson)

<details>
<summary>Click to for more samples</summary>

- [Asia](/samples/asia.geojson)
- [Europe](/samples/europe.geojson)
- [North America](/samples/north-america.geojson)
- [South America](/samples/south-america.geojson)
- [Africa](/samples/africa.geojson)
- [Oceania](/samples/oceania.geojson)
- [Antarctica](/samples/antarctica.geojson)
</details>

## Describe structure and features of geojson

GeoJSON is a format for encoding a variety of geographic data structures.  
GeoJSON supports the following geometry types: Point, LineString, Polygon, MultiPoint, MultiLineString, and MultiPolygon. Geometric objects with additional properties are Feature objects. Sets of features are contained by FeatureCollection objects.  

## Make a GeoJSON in QGIS

[Download QGIS](https://qgis.org/en/site/forusers/download.html)  
[Output Sample](/samples/qgis-output.geojson)  
[Compare your file](https://quickdiff.net/)  

## Read a GeoJSON file with Javascript

[Snippet](./Snippets.md#Read%20points)
