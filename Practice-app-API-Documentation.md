# API Documentation

* [Event Related Endpoints](#event-related-endpoints)
  + [/api/v1.0/events POST - Create an Event](#-api-v10-events-post---create-an-event)
* [Sport Related Endpoints](#sport-related-endpoints)
  + [/api/v1.0/sports GET - Basic Filtering Of Sports](#-api-v10-sports-get---basic-filtering-of-sports)

## Event Related Endpoints

### /api/v1.0/events POST - Create an Event
**Endpoint:** api/v1.0/events   
**Method:** POST   
**Authorization:** Not Needed   
**Author:** Elif Sema Balcıoğlu   
**Body Parameters:** 
```
 {
             “name” : Name of the event, title. required
             “creator_user” : Id of the user creating the event. Id must be registered to a user. required
             “location” : Address of the event, given using basic English. required
             “sport” : Id of the sport. Between 102-120. required
             “date” : Date of the event. Format is "YYYY-MM-DDTHH:MM required
}
```
**Expected Response When No Error:**
```
{
             "creator_user": Id of the user creating the event.
             "date": Date of the event.
             "entered_address":  Address of the event, given using basic English. Same as location on parameters.
             "formatted_address": Formatted address by Google Maps API.
             "id": Id of the event.
             "latitude": Latitude of the location.
             "longitude": Longitude of the location.
             "name": Name of the event, title.,
             "sport": Id of the sport.
}
```
**Responses:**   
**201:** "Event created and added to database."
Example Response:
```
{
              "creator_user": 1,
              "date": "10.12.2021",
              "entered_address": "Trabzon",
              "formatted_address": "Trabzon, Ortahisar/Trabzon, Turkey",
              "id": 2,
              "latitude": 41.0026969,
              "longitude": 39.7167633,
              "name": "abc",
              "sport": 103
}
```
**400:** "Body parameters are not correct."  
Example Response:
```
{
              "error": "Parameters are not correct"
}
``` 
**503:**"There is an error, try later."   
```
{
              "error": "Service Unavailable"
}
``` 
## Sport Related Endpoints

### /api/v1.0/sports GET - Basic Filtering of Sports  
**Endpoint:** api/v1.0/sports?keyword=\<keyword\>  
**Method:** GET  
**Authorization:** Not Needed  
**Author:** Elif Sema Balcıoğlu  
**Notes:** Please note that exact match between the keyword is needed. “Basketball” will not match the keyword “basket”.  
**Expected Response When No Error:**  
```
{
               "sports": List of sports which contain the keyword in their names.
               [
                  {
                     "id": Id of the sport.
                     "sport": Name of the sport.
                  }
               ]
}
```
Responses:   
**200:**  "Result returned with no error"  
Example Response for \<keyword\> = sp:
```
{
               "sports": [
                  {
                     "id": 103, 
                     "sport": "Motorsport"
                  }
               ]
}
```
**503:** "Service unavailable"
```
{
              "error": “Service unavailable”
}
```