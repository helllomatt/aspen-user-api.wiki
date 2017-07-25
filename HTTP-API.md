# Authenticating Users via OAuth2

__Method__ `POST`
```
v1/users/authenticate
```

|parameter|value|description
|---|---|---
|grant_type|password|type of grant to give
|client_id|_yourclient_|client to grant against
|username|_username_|user's login username
|password|_password_|user's password

__Response__
```json
{
  "access_token": "<access token>",
  "expires_in": 86400,
  "token_type": "bearer",
  "scope": null,
  "refresh_token": "<refresh_token>"
}
```

# Authenticating Users via Session

__Method__ `POST`
```
v1/users/login
```

|parameter|value|description
|---|---|---
|username|_email_|user's email address
|password|_password_|user's password

__Response__
```json
{
    "status": "success",
    "data": []
}
```

> _Note: this requires you to call the `v1/users/logout/` endpoint_

# Deauthenticating Session Users
__Method__ `GET`
```
v1/users/logout
```

__Response__
```json
{
    "status": "success",
    "data": []
}
```

# Validating Authentication

__Method__ `any`
```
v1/users/validate-authentication
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

__Response__
```json
// successful
{
  "status": "success",
  "data": []
}

// failure
{
  "status": "error",
  "message": "Unauthorized."
}
```

# Refreshing Tokens

__Method__ `POST`
```
v1/users/authenticate
```

|parameter|value|description
|---|---|---
|grant_type|refresh_token|type of grant to give
|client_id|_client id_|the client id to authenticate against
|refresh_token|_refresh token_|the refresh token given when authenticating last time

__Response__
```json
{
  "access_token": "<access token>",
  "expires_in": 86400,
  "token_type": "bearer",
  "scope": null,
  "refresh_token": "<refresh_token>"
}
```

# Registering a User

__Method__ `POST`
```
v1/users/register
```


|parameter|description
|---|---
|name|User's first _and_ last name
|email|Email address
|password|Password

__Response__
```json
// success
{
    "status": "success",
    "data": {
        "id": 0
    }
}

// error
{
    "status": "fail",
    "data": {
        "message": "bad email (example)",
        "code": 10
    }
}
```

# Activating a User

__Method__ `POST`
```
v1/users/activate
```


|parameter|description
|---|---
|email|user's email address
|code|activation code created at registration time.

__Response__
```json
// successful
{
    "status": "success",
    "data": {}
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Reset Password Request
__Method__ `POST`
```
v1/users/reset-password-request
```

|parameter|description
|---|---
|email|user's email address

__Response__
```json
// successful
{
    "status": "success",
    "data": {}
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Reset Password
__Method__ `POST`
```
v1/users/reset-password
```

|parameter|description
|---|---
|email|user's email address
|code|password reset code sent to them
|password|new password

__Response__
```json
// successful
{
    "status": "success",
    "data": {}
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Update user information
__Method__ `POST`
```
v1/users/update
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

|parameter|description
|---|---
|email|same or new email address
|name|user's full name

__Response__
```json
// success
{
    "status": "success",
    "data": {
        "reactivate": false
    }
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

> Changing the email address requires the user to reactivate their account. They can continue to use it, but will be locked from continuing to do things that they were able to do with an activated account.
>
> If the user has not activated their account, then they will just need to do that with the newly provided email address

# Change a password
__Method__ `POST`
```
v1/users/change-password
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

|parameter|description
|---|---|
|password|new password

__Response__
```json
// successful
{
    "status": "success",
    "data": {}
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Deleting account
__Method__ `POST`
```
v1/users/delete
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

|parameter|description
|---|---
|email|current user's email
|password|current user's password

__Response__
```json
// successful
{
    "status": "success",
    "data": {}
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Getting self
__Method__ `GET`
```
v1/users/self
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

__Response__
```json
// successful
{
    "status": "success",
    "data": {
        "user": {
            ...
        }
    }
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Adding Permissions to a User
__Method__ `POST`
```
v1/users/add-permission
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

|parameter|description
|---|---
|user_id|the id of the user to add the permission to
|name|the name of the permission

__Response__
```json
// successful
{
    "status": "success",
    "data": {
        "permission_added": true
    }
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

> You must have specific permission (`give-self-permissions`) to add permissions to yourself (as well as others (but that's implied)).

# Removing Permissions from a User
__Method__ `POST`
```
v1/users/remove-permission
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

|parameter|description
|---|---
|user_id|the id of the user to remove the permission from
|name|the name of the permission

__Response__
```json
// successful
{
    "status": "success",
    "data": {
        "permission_removed": true
    }
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Creating Permissions
__Method__ `POST`
```
v1/users/permissions/create
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

|parameter|description
|---|---
|name|the name of the permission

__Response__
```json
// successful
{
    "status": "success",
    "data": {
        "permission_id": 1
    }
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```

# Deleting Permissions
__Method__ `POST`
```
v1/users/permissions/delete
```

__Headers__ (if using OAuth2)
```
Authorization: Bearer <token>
```

|parameter|description
|---|---
|name|the name of the permission

__Response__
```json
// successful
{
    "status": "success",
    "data": {
        "deleted": true
    }
}

// error
{
    "status": "error",
    "message": "somemessage"
}
```