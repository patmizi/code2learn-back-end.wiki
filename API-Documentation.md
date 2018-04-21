# API Documentation

## /add-user - POST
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

## /verify-user - POST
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