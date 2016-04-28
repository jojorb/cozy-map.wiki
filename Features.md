# Map Features

### quick words about mapping on webapp
Making a web map, which uses the "tiles" from most Map webservice like google map openstreetmap ..., they will be in Sperical Mercator (EPSG 3857 or srid: 900913). But, even though the map is in Web Mercator(EPSG: 3857), the actual coordinates (latitude, longitude) used are in lat-long (EPSG: 4326), so you give the coordinates in Lat-long, and the API automatically transforms it to the appropriate Web Mercator coordinates.  
**example:**  

When pushing a .GeoJSON (EPSG:4326) data to Leaflet, the API automatically switch data to EPSG:3857.

In fact:  
EPSG 4326 uses a coordinate system the same as a GLOBE (curved surface). EPSG 3857 uses a coordinate system the same as a MAP (flat surface).

EPSG: 4326 uses a coordinate system on the surface of a sphere or ellipsoid of reference.
EPSG: 3857 uses a coordinate system PROJECTED from the surface of the sphere or ellipsoid to a flat surface.

Example of Tiles behavior:
more info [here](https://en.wikipedia.org/wiki/Tiled_web_map)
![tiles](http://www.intechopen.com/source/html/38302/media/TilePyramid.jpg)


## Search

On the sidebar search panel you are able to select two icons.  
Double click on one of them to alternate the show/hide function.  

Search are all in `https` requests to [OSM/Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim) and include also the reverse geocoding feature as `latitude longitude`.  
why is there no auto-completion [?](http://wiki.openstreetmap.org/wiki/Nominatim_usage_policy#Unacceptable_Use)  
For auto-completion there is a possibility to set up your own [OSRM server](https://github.com/Project-OSRM/osrm-backend/wiki/Running-OSRM)  
or use some API such as [Mapzen](https://mapzen.com/projects/valhalla/) or [Mapbox's](https://www.mapbox.com/developers/api/directions/) geocoding services. Both of them are doing great things for Open street Map. Here are some more informations about the Leaflet Routing Machine [LRM](http://www.liedman.net/leaflet-routing-machine/api/).

Leaflet Routing Machine API is based on Project-OSRM:  

An example of a basic search via a Project-OSRM API request  
`http://{server address}/{service}?{parameter}={value}`   

`GET https://nominatim.openstreetmap.org/search`  
with  
`https://nominatim.openstreetmap.org/search?q={} nation&limit=5&format=json&addressdetails=1&json_callback=_l_geocoder_11`

The response is returned as JSON object by default. If you call from within Javascript and want to specify a callback function that should be called use the jsonp={callback name} parameter. Until 4.9.1 and output={json|gpx} parameter was supported, which is now removed.

Each response has the following general structure:

```json
{
  "status": 200,
  "status_message": "Message text",
  .....
}
```

For more informations check that [here](https://github.com/Project-OSRM/osrm-backend/wiki/Server-api)


### Simple search :markerIcon.
There is no auto completion but after any hit on ENTER it will display some nearby propositions.
You are also able to paste coordinates `latitude longitude` or `latitude, longitude`.
As soon as it will find the place you query, a marker will be dropped on the map. This marker is not draggable and will popup the address and some extend informations. Just, double click on the marker to make it disappear. Only one marker at a time will be allow on map.

### Search a route with the car icon.
This is a much complex way of search and more versatile. It work like the simple search but this time the markers are draggable and auto update address or coordinates of where it stand when drag end. It make it ease the way to find where you want to start or end your trip by dragging markers.  
When both start and end path are filled-up, it will focus on the Bbox route from A to B.  
Info like the the kilometers and average time to reach your destination are available as well as the steps with symbols of the momentum of your path.  
At anytime, you can update your way and add an extra marker with the `+` button or simply drag the path line to extend it where you want, it will add a third markers for you. Reverse the way points is an option with up and down arrow.

### Search a Point Of Interest OSM Nodes
it use the Overpass API
A simple overpass request to fetch data from OSM look like:

```js
url: 'http://overpass-api.de/api/interpreter?data=' +
'[out:json];node({lat1},{lon1},{lat2},{lon2})' +
'[amenity="amenity"]' +
';out;',
```
where [amenity="**amenity**"] is the "value" [links](http://wiki.openstreetmap.org/wiki/Key:amenity)

example for coffee shop:

```js
url: 'http://overpass-api.de/api/interpreter?data=' +
'[out:json];node({lat1},{lon1},{lat2},{lon2})' +
'[amenity="cafe"]' +
';out;',
```
example to be more specific, like to find a "Starbucks"

```js
url: 'http://overpass-api.de/api/interpreter?data=' +
'[out:json];node({lat1},{lon1},{lat2},{lon2})' +
'[amenity="cafe"]' + '[name=Starbucks]'
';out;',
```

if the name contain several words don't forget to give them '" "' like this:

```js
url: 'http://overpass-api.de/api/interpreter?data=' +
'[out:json];node({lat1},{lon1},{lat2},{lon2})' +
'[amenity=fast_food]' + '[name="Burger King"]'
';out;',
```

name can help you to go deeper into your search, as many other way given by osm.
double click on the marker icon will remove the marker and the located poi from the map.

### Location
Location can be switch on/off and is based on informations from your web browser [W3C Geolocation API](https://en.wikipedia.org/wiki/W3C_Geolocation_API).

### Hash address bar
Expose the center of the map inside the address bar `#zomm/latitude/longitude`.  

ex: `http://localhost:9099/#3/46.86/3.87`  
*should be able to update your position by enter a new position directly inside the address bar.*

