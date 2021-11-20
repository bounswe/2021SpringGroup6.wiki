# API Documentation
* [User Related Endpoints](#user-related-endpoints)
  + [/users POST - Create a User](#users-post---create-a-user)
  + [/users/login POST - Login](#userslogin-post---login)
  + [/users/logout POST - Logout](#userslogout-post---logout)
  + [/users/<user_id>/following POST - Follow User](#usersuser_idfollowing-post---follow-user)  
  + [/users/<user_id>/following DELETE - Unfollow User](#usersuser_idfollowing-delete---unfollow-user) 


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


### /users/login POST - Login
**Endpoint:** /users/login/  
**Method:** POST   
**Authorization:** Not Needed   
**Author:** Elif Sema Balcıoğlu   
**Body Parameters:** 
```
 {
             “identifier” : Identifier(username) of the user. required
             “password” : Password of the user. required
}
```
**Expected Response When No Error:**
```
{
             "token": Authorization token for the user.
             "user_id": Id of the user.
}
```
**Responses:**   
**200:** "User is authenticated."
Example Response:
```
{
              "token": "952c07e2afc8fd0307fd3eb5c130526d3d43ac3c",
              "user_id": 5,
}
```
**400:** "Body parameters are not correct."  
Example Response:
```
{
    "message": {
        "identifier": [
            "Ensure this field has at least 3 characters."
        ]
    }
}
``` 
**403:** "Credentials are not correct."  
Example Response:
```
{
    "message": "Check credentials."
}
``` 
**500:**"There is an error, try later."   
```
{
    "message": "Try later."
}
```


### /users/logout POST - Logout
**Endpoint:** /users/logout/  
**Method:** POST   
**Authorization:** Needed   
**Author:** Elif Sema Balcıoğlu   
**Header Parameters:** 
```
Authorization: Token <Token of the user>
```
**Expected Response When No Error:**
```
{
    "message": "Successfully logged out."
}
```
**Responses:**   
**200:** "User successfully logged out."
Example Response:
```
{
    "message": "Successfully logged out."
}
```
**401:** "Invalid token."  
Example Response:
```
{
    "message": "Invalid token."
}
``` 
**500:**"There is an error, try later."   
```
{
    "message": "Try later."
}
```


### /users/<user_id>/following POST - Follow User
**Endpoint:** /users/<user_id>/following/  
**Method:** POST   
**Authorization:** Needed   
**Author:** Elif Sema Balcıoğlu   
**Path Parameters:** 
```
user_id: user_id of the following user, integer.
```
**Header Parameters:** 
```
Authorization: Token <Token of the user>
```
**Body Parameters:**  
```
{
             “user_id”: Id of the user to follow. required
}
```
**Responses:**   
**200:** "User successfully followed."
**401:** "Invalid token."  
Example Response:
```
{
    "message": "Invalid token."
}
``` 
```
{
    "message": "Login required."
}
``` 
**403:** "Not allowed to follow for another user."   
```
{
    "message": "Not allowed to follow for another user."
}
```
**400:** "Input not correct."   
```
{
    "user_id": [
        "A valid integer is required."
    ]
}
```
```
{
    "message": "User cannot follow itself."
}
```
```
{
    "message": "Enter a valid user_id to follow."
}
```
```
{
    "message": "User already followed."
}
```
**500:**"There is an error, try later."   
```
{
    "message": "Try later."
}
```


### /users/<user_id>/following DELETE - Unfollow User
**Endpoint:** /users/<user_id>/following/  
**Method:** DELETE 
**Authorization:** Needed   
**Author:** Elif Sema Balcıoğlu   
**Path Parameters:** 
```
user_id: user_id of the following user, integer.
```
**Header Parameters:** 
```
Authorization: Token <Token of the user>
```
**Body Parameters:**  
```
{
             “user_id”: Id of the user to unfollow. required
}
```
**Responses:**   
**200:** "User successfully unfollowed."
**401:** "Invalid token."  
Example Response:
```
{
    "message": "Invalid token."
}
``` 
```
{
    "message": "Login required."
}
``` 
**403:** "Not allowed to unfollow for another user."   
```
{
    "message": "Not allowed to unfollow for another user."
}
```
**400:** "Input not correct."   
```
{
    "user_id": [
        "A valid integer is required."
    ]
}
```
```
{
    "message": "Enter a valid user_id to follow."
}
```
**500:**"There is an error, try later."   
```
{
    "message": "Try later."
}
```
