# API Documentation

## /user/add - POST
Checks if a user exists, if not it will create one
### Sample JSON request body:
```json
{
  "username": string,
  "password": string,
  "traits": {
    "category_1": int,
    "category_2": int,
    "category_3": int,
    "category_4": int,
    "category_5": int
  }
}
```
### Sample Response
```json
{
  "username": string,
  "password": string,
  "traits": {
    "category_1": int,
    "category_2": int,
    "category_3": int,
    "category_4": int,
    "category_5": int
  },
  "_id": string
}
```

## /user/verify - POST
Returns the user's corresponding access token. An access token is needed for various actions on the web app.
### Example JSON request body
```json
{
    "username": string,
    "password": string
}
```
### Sample Response
```json
{
    "token": string
}
```

## /event/list- POST, GET
Returns a list of events <br/>
GET - Unbiased list <br/>
POST - Filtered by personal traits
### Example JSON request body (POST)
```json
{
    "_id": string,
    "from_date": string,
    "to_date": string
}
```

### Sample Response
```json
[
    {
        "description": string,
        "title": string,
        "date_end": string,
        "date_start": string,
        "host": string,
        "location": string,
        "_id": string
    }
]
```

## /event/get/{id} - GET
Will return detailed information for a particular event, given the event id.
### Sample Response
```json
{
    "description": string,
    "title": string,
    "date_end": string,
    "date_start": string,
    "host": string,
    "location": string,
    "_id": string
}
```

## /person/events/get - POST
Will return a list of saved events for the current person/
### Example JSON request body
```json
{
    "_id": string
}
```
### Sample Response
```json
[
    {
        "event-id": string
    }
]
```

## /person/events/save - POST
Will save an event under a persons name
### Example JSON request body
```json
{
    "_id" string,
    "event": {
        "event-id": string
    }
}
```
### Sample Response
It will return an array of saved groups
```json
[
    }
        "description": string,
        "title": string,
         "url": string,
         "date_end": string,
         "date_start": string,
         "host": string,
         "location": string,
         "_id": string,
         "image": string
    }
]
```
## /person/groups/list - POST
Will make a list of groups that the user has been matched with for events, given personid.
### Example JSON request body
```json
{
    "_id": string
}
```
### Sample Response
```json
[
    {
        "_id": string,
        "event": {
            "description": string,
            "title": string,
            "date_end": string,
            "date_start": string,
            "host": string,
            "location": string,
            "attributes": Array,
            "_id": string
        },
        "members": [
            {
                "traits": Object,
                "_id": string,
                "last_logged_in": string,
                "first_name": string,
                "last_name": string
            }
        ]
    }
]
```
## /person/group/join - POST
Puts the user in matchmaking mode for the specified event.
### Example JSON request body
```json
{
    "person-id": string,
    "event-id": string
}
```
### Sample Response
```json
null
```
## /person/groups/get/{id} - GET
Gets the information for a particular group, given the event group 
### Sample Response
```json
{
    "_id": string,
    "event": {
        "description": string,
        "title": string,
        "date_end": string,
        "date_start": string,
        "host": string,
        "location": string,
        "attributes": Array,
        "_id": string
     },
     "members": [
        {
            "traits": Object,
            "_id": string,
            "last_logged_in": string,
            "first_name": string,
            "last_name": string
         }
     ]
}
```
## /person/queue/list - POST
Get the queue status of the individual
### Example JSON request body
```json
{
    "_id": string
}
```
### Sample Response
```json
[
    {
        "_id": string, - queue-id
        "event-id": string,
        "person-id": string
    }
]
```

## /person/queue/remove - POST
Removed a person from a queue, given an event and person id
### Example JSON request body
```json
{
    "_id": string,
    "event-id": string
}
```
### Sample Response
```json
null
```