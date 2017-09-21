## Registration ##

Registration new user in game.

### Method ###
POST

### URL Format ###
https://technogwent-api-010.herokuapp.com/api/join

### Example Request ###
```
POST https://technogwent-api.herokuapp.com/api/join
Origin: https://testgwent.herokuapp.com
Content-Type: application/json
```
```
{
  "login" : "test",
  "password" : "test",
  "email" : "test@test.test"
}
```

## Properties ##

| **Name** | **Description** |
|:---------|:----------------|
| login    | User's nikname  |
| password | User's password |
| email    | User's email address |

### Example Response ###
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://testgwent.herokuapp.com
Access-Control-Allow-Credentials: true
Content-Type: application/json;charset=UTF-8
```
```
{
  "message": "User signed up"
}
```

## Update user profile ##

Update user profile data (password or/and email).
Update login is not allowed. It must be the same.

### Method ###
PUT

### URL Format ###
https://technogwent-api-010.herokuapp.com/api/user

### Example Request ###
```
PUT https://technogwent-api.herokuapp.com/api/user
Origin: https://testgwent.herokuapp.com
Content-Type: application/json
```
```
{
  "login" : "admin",
  "password" : "admin",
  "email" : "admin@admin.admin"
}
```

## Properties ##

| **Name** | **Description** |
|:---------|:----------------|
| login    | User's nikname  |
| password | User's password |
| email    | User's email address |

### Example Response ###
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://testgwent.herokuapp.com
Access-Control-Allow-Credentials: true
Content-Type: application/json;charset=UTF-8
```
```
{
  "message": "User profile data updated"
}
```