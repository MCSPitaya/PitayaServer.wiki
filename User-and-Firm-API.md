# 0. Endpoints
  - [/api/user/info (GET)](#10-user-information)
  - [/api/user/{id}/info (GET)](#11-arbitrary-user-information)
  - [/api/user/password (POST)](#12-changing-password)
  - [/api/firm/info (GET)](#20-firm-information)
  - [/api/firm/info (POST)](#21-updating-firm-information)
  - [/api/firm/users (GET)](#22-firm-user-list)
  - [/api/firm/addUser (POST)](#23-adding-users)
  - [/api/court (GET)](#31-court-list)

# 1. User Information
## 1.0 User Information
To get information about the current user, contact `GET /api/user/info`. The response will have the following format:

```json
{
  "id":1,
  "username":"test",
  "name":"Test User",
  "email":"test@test.com",
  "firm":"Pitaya Test Firm"
}
```
## 1.1 Arbitrary User Information
To get information about any user in your firm or technical users (technical users are system internal users for representing automated actions), contact `GET /api/user/{id}/info`. This will return the user information for the user with the given `id` like in _1.0 - User Information_.

### Error Codes
* `404 - Not Found` : There exists no user with the given id that is a member of the current firm or that is a technical user.

## 1.2 Changing Password
To change the password of the current user, contact `POST /api/user/password` with the following payload:

```json
{
  "oldPassword":"password",
  "newPassword":"p4s5w0rD"
}
```

The old password will be validated and if it matches the current password, the user's password will be changed.

### Error Codes
* `400 - Bad Request` : payload invalid, the old password does not match the current one or the new password does not match the password requirements. Consult the response for more detail.

# 2. Firm Management
## 2.0 Firm Information
To get information about the current firm, contact `GET /api/firm/info`. This will respond with information about the firm in the following format:

```json
{
  "id":1,
  "name":"Pitaya Test Firm",
  "street":null,
  "number":null,
  "zipCode":null,
  "city":null,
  "userCount":1
}
```

## 2.1 Updating Firm Information
**This endpoint is requires authorization: FIRM_MODIFY**

To update the firm information, contact `POST /api/firm/info` with a payload of the given format:

```json
{
  "name":...,
  "street":...,
  "number":...,
  "zipCode":...,
  "city":...
}
```

Fields with a `null` value or that are missing are ignored and the remaining fields are updated.

### Error Codes
* `400 - Bad Request` : The request payload has an invalid format.
* `401 - Unauthorized` : The user does not have the authorization to modify firm information.

## 2.2 Firm User List
To get a list of all the users in the current firm, contact `GET /api/firm/users`. This will respond with a list of user information, where each entry is formatted like the response in _1.0 - User Information_.

## 2.3: Adding Users
**This endpoint requires authorization: USER_CREATE**

The client contacts the server with a POST-request to the endpoint `/api/firm/addUser` with the following payload:

```json
{
  "username":"test",
  "name":"Test User",
  "email":"test@test.com",
  "password":"password"
}
```

The server will validate the inputs and - if the username and email are both available - create a user with the given information.

### Error Codes
* `400 - Bad Request` : payload structure or content invalid or username/email already taken.
* `401 - Unauthorized` : The user has no authorization to create new users.

# 3. Court Information
## 3.1 Court List
To get a list of all the courts, contact `GET /api/court`. This will respond with information about the courts in the following format:

```json
[
  {
    "id": 1,
    "name": "Kanzlei Schlichtungsbehörde",
    "street": "Bäumleingasse",
    "number": "5",
    "city": "Basel",
    "zipCode": "4051",
    "telNumber": "+41 61 267 64 39",
    "email": null
  },
  ...
]
```
