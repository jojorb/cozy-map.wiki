# Map Features

## Geolocation

If you click on the side bar search icon you will see 2 icons. Click on one of them to switch it show/hide inside the sidebar.

search are https requests from [OSM/Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim) and include also reverse geocoding `latitude longitude`.  
why is there no auto-completion [?](http://wiki.openstreetmap.org/wiki/Nominatim_usage_policy#Unacceptable_Use)  
For auto-completion there is a possibility to set up your own [OSRM server](https://github.com/Project-OSRM/osrm-backend/wiki/Running-OSRM)  
or use some API such as [Mapzen](https://mapzen.com/projects/valhalla/) or [Mapbox's](https://www.mapbox.com/developers/api/directions/) geocoding services. Both of them are doing great things for Open street Map. Here for more informations about the Leaflet Routing Machine [LRM](http://www.liedman.net/leaflet-routing-machine/api/).

### Simple search with the marker icon.

Technical info:  
search is a via Project-OSRM API request  
`http://{server address}/{service}?{parameter}={value}`   
`GET https://nominatim.openstreetmap.org/search` with  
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

more informations [here](https://github.com/Project-OSRM/osrm-backend/wiki/Server-api)

general info:  

There is no auto completion but after hit enter it will show you some nearby proposition.
You are also able to paste some coordinates `latitude longitude` or `latitude, longitude`.
As soon as it find the place you enter a marker will be dropped on the map and adjust a little focus. This marker is not draggable and will popup the address and some extend informations. Just double click on it to make it disappear. Only one marker at a time will be allow on map.

### Search a route with the car icon.
This is a much complex way of search but more versatile. It works like the simple search but this time the markers are draggable and auto update the name of the place or the coordinates of where it stand. So it make it easier to find exactly where you want to start or end your trip by dragging it and check for the name of the place.  
When both start and end path are filled-up, it will focus on the path to be readable from A to B and show you the kilometers and the average time to reach your destination. It's also provide you the steps with symbols of the momentum of your path. At anytime you can change you mind and add a side marker with the `+ icon` or drag the path line and extend it where you want with a third or more markers. Or you can reverse the way points A to B 2 B to A.

### Search a Point Of Interest OSM Nodes _soon_

it use the request Overpass API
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

if the name is in several words don't forget to give them '""' like this:

```js
url: 'http://overpass-api.de/api/interpreter?data=' +
'[out:json];node({lat1},{lon1},{lat2},{lon2})' +
'[amenity=fast_food]' + '[name="Burger King"]'
';out;',
```

name can help you to go deeper into your search, as many other way given by osm.

### Location
Location can be switch on/off and is based on informations from your web browser [W3C Geolocation API](https://en.wikipedia.org/wiki/W3C_Geolocation_API).

### Hash address bar
Expose the center of the map inside the address bar `#zomm/latitude/longitude`.  

ex: `http://localhost:9099/#3/46.86/3.87`  
*should be able to update your position by enter a new position directly inside the address bar.*
