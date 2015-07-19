# API
COZYdb [Model documentation](http://cozy.github.io/cozy-db/doc/classes/Model.html)  
COZYdb [Controler documentation](http://cozy.github.io/cozy-db/doc/classes/Controller.html)

  * configuration (homedata data)


### configuration
configuration api is an api built to interact with user preferences.  
User preferences are stored into a JSON object, describe as follow.

route: [routes.coffee](https://github.com/RobyRemzy/cozy-map/blob/master/server/controllers/routes.coffee)  
model: [homedata_model.coffee
](https://github.com/RobyRemzy/cozy-map/blob/master/server/models/homedata_model.coffee)  
controler:  [homedata_controler.coffee](https://github.com/RobyRemzy/cozy-map/blob/master/server/controllers/homedata_controler.coffee)  

The API `configuration` got only one element which can be update by the user when needed. Check all the JSON forms with [HTTPie](https://github.com/jkbrzt/httpie#json)  

**POST request**  
`http --form POST http :9240/api/configuration/`  

**GET request:**  
`http :9240/api/configuration/`  

*note: check your `_id` or `id` it will be the unique element of the object. You will have to cp the id to do a PUT or DEL req.*

**PUT request:**  
`http --form PUT http :9240/api/configuration/(_id) kilometres=false Miles=true`  

**DEL request:**  
`http DELETE http :9240/api/configuration/(_id)`
