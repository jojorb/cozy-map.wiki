* [Nominatim API](https://github.com/RobyRemzy/cozy-map/wiki/apihelp#nominatim)
* [Overpass API](https://github.com/RobyRemzy/cozy-map/wiki/apihelp#overpass)


***


## Nominatim

why is there no auto-completion [?](http://wiki.openstreetmap.org/wiki/Nominatim_usage_policy#Unacceptable_Use)  
Here are some more informations about the Leaflet Routing Machine [LRM](http://www.liedman.net/leaflet-routing-machine/api/). Leaflet Routing Machine API is based on Project-OSRM.

An example of a basic search via a Project-OSRM API request  
`http://{server address}/{service}?{parameter}={value}`   

`GET https://nominatim.openstreetmap.org/search`  
with  
`https://nominatim.openstreetmap.org/search?q={} nation&limit=5&format=json&addressdetails=1&json_callback=_l_geocoder_11`

The response is returned as a JSON object by default.
Each response has the following general structure:

```json
{
  "status": 200,
  "status_message": "Message text",
  .....
}
```

For more informations check that [here](https://github.com/Project-OSRM/osrm-backend/wiki/Server-api)


## Overpass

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

