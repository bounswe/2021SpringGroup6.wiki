# API Documentation
* [User Related Endpoints](#user-related-endpoints)
  + [/users POST - Create a User](#users-post---create-a-user)
  
## User Related Endpoints

### /users POST - Create a User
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
