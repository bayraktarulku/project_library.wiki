# project_library

Project is a written in Python.

## API References

## Request
### User Create
```http
POST /api/user
{
    "username": "user",
    "password": "user",
    "email": "user@project.net",
    "is_admin": 1,
    "is_active": 1
}
```
## Response
### On Success
```json
{
    "status": "OK",
    "record": {
        "status": "OK",
        "user": "user"
    }
}
```

### On Failure
```json
{
    "status": "ERROR"
}
```
## Request
### User Delete
```http
DELETE /api/user?id=1

```
## Response
### On Success
```json
{
    "status": "OK",
    "user": {
        "status": "OK"
    }
}
```

### On Failure
```json
{
    "status": "OK",
    "user": {
        "status": "error"
    }
}
```
## Request
### User Change Password
```http
PUT /api/user

{
    "username": "user",
    "password": "user",
    "new_password": "root",
    "email": "user@project.net"
}
```
## Request
### Author Create
```http
POST /api/author
{
    "fullname": "Tess Gerritsen"
}
```
## Request
### Author Delete
```http
DELETE /api/user?id=1

```
## Request
### Type Create
```http
POST /api/type
{
    "name": "Detective"
}
```
## Request
### Type Delete
```http
DELETE /api/type?id=1

```

## Request
### Test Script
```text
  ### test_script ###
```

![test_script]( ### ADDED TEST SCRIPT ###)