# First session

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

[Download sample](samples/sample.geojson)

<details>
<summary>Click to for more samples</summary>

- [Asia](samples/asia.geojson)
- [Europe](samples/europe.geojson)
- [North Americ](/samples/north-america.geojson)
- [South Americ](/samples/south-america.geojson)
- [Africa](samples/africa.geojson)
- [Oceania](samples/oceania.geojson)
- [Antarctica](samples/antarctica.geojson)
</details>

## Describe structure and features of geojson

GeoJSON is a format for encoding a variety of geographic data structures.  
GeoJSON supports the following geometry types: Point, LineString, Polygon, MultiPoint, MultiLineString, and MultiPolygon. Geometric objects with additional properties are Feature objects. Sets of features are contained by FeatureCollection objects.  
![GeoJSON Feature Types](images/geojson-feature-types.png)  

## Make a GeoJSON in QGIS

[Video]()  
[Download QGIS](https://qgis.org/en/site/forusers/download.html)  
[Output Sample](samples/qgis-output.geojson)  
[Compare your file](https://quickdiff.net/)  
![QGIS Screenshot](images/qgis-screenshot.png)  

## Read a GeoJSON file with Javascript

GeoJSON is a JSON format for representing spatial data. It can represent spatial data with different properties, such as latitude and longitude, altitude, distance and any arbitrary value. GeoJSON is simple to understand and easy to read, making it a great format for storing spatial data.  
You can create GeoJSON files from scratch by specifying the coordinates to define points, polylines, or polygons or any of the other supported geometry types. It is also possible to import data from other file formats such as CSV or Shapefiles directly into GeoJSON.  

```
function readPoints(inPts) {
  var pts = [];
  var idx = 1;
  while (idx < inPts.length) {
    var secondPt = inPts[idx];
    var firstPt = inPts[idx - 1];

    console.log(firstPt);

    idx++;
  }

  return pts;
}
```

## ThreeJS scene setup

Create a threejs viewer.  
Three.js is a cross-browser JavaScript library and application programming interface (API) used to create and display animated 3D computer graphics in a web browser.  
We will be using this library to procedurally create and render geometry on a web-page.  
It is a general purpose 3D visualization library - so we'll be doing the heavy lifting to read and interpret data from the GeoJSON file in a threejs compliant representation.  

<details>
<summary>Snippet</summary>

```

let renderer, scene, camera, controls;

function init() {
  renderer = new THREE.WebGLRenderer();
  renderer.setSize( window.innerWidth, window.innerHeight );
  document.body.appendChild( renderer.domElement );
  
  
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera( 40, window.innerWidth / window.innerHeight, 1, 10000 );
  camera.position.set( 20, 20, 20 );
  controls = new THREE.OrbitControls( camera, renderer.domElement );
  
  scene.add( new THREE.AmbientLight( 0x222222 ) );
  let light = new THREE.DirectionalLight( 0xffffff, 1 );
  light.position.set( -20, 40, 0 );
  scene.add( light );
  scene.add( new THREE.AxesHelper( 20 ) );
  
  window.addEventListener( 'resize', onWindowResize, false );
}

function animate() {
  requestAnimationFrame( animate );
  renderer.render( scene, camera );
}

function onWindowResize(){
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize( window.innerWidth, window.innerHeight );
}


init();
animate();

let geometry = new THREE.SphereGeometry( 5, 12, 8 );

let material = new THREE.MeshPhongMaterial( {
  color: 0x00ffff, 
  flatShading: true,
  transparent: true,
  opacity: 0.7,
} );

let mesh = new THREE.Mesh( geometry, material );

scene.add( mesh );

```

</details>






Show samples to create three cubes, cylinders, cones, pyramids, fbx

Show samples for all kinds of materials, load gltf

Quick note about threejs lights

Load animation




Show samples to create Line
- Change line axis
- Do arbitrary transform
- Add something to third dimension (Line doesn't play too well, here's how you could create a histogram)




---

# Second session

## Draw line with the points

```
function transformPoint(inPt) {
  let outPt = new THREE.Vector3(inPt[0], 0, inPt[1]);
  return outPt;
}

function createLine(pts) {
  let threePts = [];
  for(let i=0; i<pts.length; i++) {
    let p = pts[i];
    let tp = transformPoint(p[0], p[1]);
    threePts.push(tp);
  }
  let material = new THREE.LineBasicMaterial({
    color: 0x0000ff
  });
  let geometry = new THREE.BufferGeometry().setFromPoints(threePts);
  let line = new THREE.Line(geometry, material);
  return line;
}

```

Let's think about `transformPoint` function.  
We pass in a coordinate and get back a coordinate. In between it does some transformation/remapping/conversion to the point.  
If math were our pure interest, we could whatever we want in this transformation process. It doesn't even have to be 3 dimensional coordinates.  

However, let's look at it from the point of view of the application we were building.  
We take in an input of coordinates from the GeoJSON files. In GeoJSON our coordinates are decimal latitude and longitude values.  

If you lay out those coordinates along axes they look like a flat sheet of paper. There's one peculiar thing about the edges of this sheet of paper though.  
If you go over from this edge you end up here. We know that because when you sail east from Japan, you run into the Americas at some point.  
Also on the upper and lower edges things seem to be getting stretched thin.  

Let's plot it directly on the XY plane.  
Seems like our friendly familiar outline of Italy.  
You recall that third dimension which we didn't use - let's use that to make our geometries along the surface of a sphere.

Coordinates goes in, coordinates come out.
This function converts all points in a 2D plane to points on a sphere.  
Look at this function, it's what's called the Mercator projection.  




## Change the projection system

In GIS, projection is the means by which you display the geometry defined by the latitudes and longitudes on a flat surface, such as paper or a screen. The earth is spherical - so some transformations have to be applied to convert points on the spherical surface of the earth to the flat plane of a map. This is done by a mathematical calculation known as a coordinate transformation.  
There are several different types of projections that are commonly used for mapping. Some examples include Mercator, Albers, Robinson, Winkel Tripel and others. None of them are perfect and the correct one depends a lot on the intended use of the map.  

![Projection Systems](images/projection-systems.png)

## Plot it on a sphere (add threejs sphere)

![ThreeJS Earth](images/geoearth-screenshot.png)  

<details>
<summary>Snippet</summary>

```

let geoearth = new GeoEarth(container, opts);

let San_Francisco = [-122.4194183, 37.774929];
let Shanghai = [121.45806, 31.22222];
let Singapore = [103.851959, 1.290270];
let Mumbai = [72.877426, 19.076090];
let Bogota = [-74.081749, 4.6097102];
let New_York = [-74.006, 40.714];

geoearth.addPoint( San_Francisco , {size: 4} );
geoearth.addPoint( Shanghai , {size: 4} );
geoearth.addPoint( Singapore , {size: 4} );
geoearth.addPoint( Mumbai , {size: 4} );
geoearth.addPoint( Bogota , {size: 4} );

geoearth.addLineString([New_York, San_Francisco], {color: 0x0000ff});
geoearth.addLineString([New_York, Bogota], {color: 0x0000ff});
geoearth.addLineString([Bogota, San_Francisco], {color: 0x0000ff});
geoearth.addLineString([Shanghai, Mumbai], {color: 0x0000ff});
geoearth.addLineString([Shanghai, Singapore], {color: 0x0000ff});
geoearth.addLineString([Singapore, Mumbai], {color: 0x0000ff});

```

</details>

## Apply animation
## Few samples of projection system