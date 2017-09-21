## Authorization ##

Authorization new user in game.

### Method ###
POST

### URL Format ###
https://technogwent-api-010.herokuapp.com/api/auth

### Example Request ###
```
POST https://technogwent-api.herokuapp.com/api/auth
Origin: https://testgwent.herokuapp.com
Content-Type: application/json
```
```
{
  "login" : "test",
  "password" : "test"
}
```

## Properties ##

| **Name** | **Description** |
|:---------|:----------------|
| login    | User's nikname  |
| password | User's password |

### Example Response ###
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://testgwent.herokuapp.com
Access-Control-Allow-Credentials: true
Content-Type: application/json;charset=UTF-8
```
```
{
  "message": "User authorized"
}
```

## Get user profile ##

Get profile of authorized user

### Method ###
GET

### URL Format ###
https://technogwent-api-010.herokuapp.com/api/auth

### Example Request ###
```
GET https://technogwent-api.herokuapp.com/api/auth
Origin: https://testgwent.herokuapp.com
```

### Example Response ###
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://testgwent.herokuapp.com
Access-Control-Allow-Credentials: true
Content-Type: application/json;charset=UTF-8
```
```
{
  "login" : "test",
  "password" : "test",
  "email" : "test@test.test"
}
```

## Logout ##

User logout from game.

### Method ###
DELETE

### URL Format ###
https://technogwent-api-010.herokuapp.com/api/auth

### Example Request ###
```
DELETE https://technogwent-api.herokuapp.com/api/auth
Origin: https://testgwent.herokuapp.com
```

### Example Response ###
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://testgwent.herokuapp.com
Access-Control-Allow-Credentials: true
Content-Type: application/json;charset=UTF-8
```
```
{
  "message": "User logged out"
}
```