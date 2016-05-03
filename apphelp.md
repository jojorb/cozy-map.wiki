here you can find some help about some of the app features.

## Explore

* [Find a place](https://github.com/RobyRemzy/cozy-map/wiki/apphelp#find-a-place)
* [Find your way](https://github.com/RobyRemzy/cozy-map/wiki/apphelp#find-your-way)
* [Easy data mining on OpenStreetMap](https://github.com/RobyRemzy/cozy-map/wiki/apphelp#easy-data-mining-on-openstreetmap)



### Find a place

The search engine is powered by [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim) the same engine use by Open Street Map. It should accept many kind of requests.

* address
* latitude, longitude
* Burger King, Paris

It's always a good idea to be as specific as possible. The results are limited to 5 answers, most of the time close to your map view.

It is not possible to have the benefit of the auto completion with the API provided by OSM Nomitim. If needed Nominatim is an Open Source project and can be installed on a personal server.

If you search was clear enough for Nominatim to find the place it will drop a marker on the map, the same thing will happened if you pick one of the five selected answers.
The Popup should display the address requested with some extend informations.
To remove the marker from the map "double click" on that one.

## Find your way

The search engine is powered by [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim) the same engine use by Open Street Map. It should accept many kind of requests.

* address
* latitude, longitude
* Burger King, Paris

It's always a good idea to be as specific as possible. The results are limited to 5 answers, most of the time close to your map view.

It is not possible to have the benefit of the auto completion with the API provided by OSM Nomitim. If needed Nominatim is an Open Source project and can be installed on a personal server.

Once the first slug "start" filled up, a draggable marker will be dropped on map. It mean that at anytime you can interact with your requests and update it on map. If you drag the marker to a place witch is unknown by Nominatim it will display the latitude, longitude (N45.3367, E5.4492) *N for North and E for East*.

Once the second slug "end" filled up, a second marker should be dropped on map, it could take some times to compute the whole way by road, when it's done a red line should appear and the map should fit in the start to end points. This feature work better if you start from a lower zoom level (country scale for city to city path).

### Easy data mining on OpenStreetMap

This search is design to aggregate some Point Of Interest or **node** (witch are different from *way*) inside the map view (bbox or (SouthWest [lat,lng], NorthEast [lat,lng]). For better knowledge in query construction you can check the documentation of [Overpass API](http://wiki.openstreetmap.org/wiki/Overpass_turbo).

---

Here are some basic examples:

[amenity=drinking_water]  
[emergency=fire_hydrant]  
[amenity=post_box]  
[amenity=pub][microbrewery=yes]  
[cuisine=japanese]  
[amenity=fast_food][name="Big Fernand"]  
[railway=station]  
[cafe=Starbucks]  

---

To submit your query you have to click on the OK button.  
To remove all your different query results, click on the recycling icon on the right side of the search input.

---

To gather some more informations about the node, open the popup of the marker by clicking on it.  
first it will display the name of the POI if it have one. the second line display some informations about how Open Street Map define it (the OSM ID of the POI).  
The next lines are some extend informations as:  

**more info**, will open a new tab with the most relevant informations about this POI.  
*note that sometimes it may display a bunch of POI info resulting from the very close proximity from each other*.  

**Edit with iD**, will open in a new tab with the Open Street Map Editor. There, you will be able to update the POI informations.  
*note that if you don't find the POI for any reasons, it should be straight on the center of the map*.

---

Drop the marker to query some POI around a 25 meters radius.  
With this little tool you will query all kinds of nodes at once and check on how OSM define them or what OSM actually know about this point on the map.  
By dragging the marker to a new place it will send an other query and display more POI.  
the Popup informations display the same options as above (name, ID, more info and edit with osm iD).  
To remove all the mini markers, double click on the big red marker dragged.

---

#### Troubleshooting

Query can be long and depend much on the level of zoom you are sending your request.
If you send a query to find some trees [natural=tree] inside a country scale it may crash and your query will mostly be dropped. try to be more specific or with a better focus on the area where you want to display you POI.  

to know the very state of you query open the console of you browser (ex: CRTL + SHIFT + K for Firefox) and read the colored informations about the query.  

sometimes Overpass cannot define the NorthEast latitude and longitude, it happen often next to the sea or next to a not well known area. Move the map or zoom out/in and send an other query. In any case F5 or refresh the whole page can save some times  

double click on the marker didn't remove all your past query's requests. sometimes it can be "glitchy" and the double click was miss understood with a drag action. In that case drop a new marker move it and then do a clean double click on that one to remove everything. you can also try to refresh the whole page, it should do the job in most case scenarios.
