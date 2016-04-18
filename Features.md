# Map Features

## Geolocation

## Search: Point Of Interest

### Overpass API
 A simpe overpass request to fetch data from OSM look like: 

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

if the name is in sevral words don't forget to give them '""' like this:

```js
url: 'http://overpass-api.de/api/interpreter?data=' +
'[out:json];node({lat1},{lon1},{lat2},{lon2})' +
'[amenity=fast_food]' + '[name="Burger King"]'
';out;',
```

name can help you to go deeper into your search, as many other way given by osm.

## Search: Directions

## Mini Map

## Zoom