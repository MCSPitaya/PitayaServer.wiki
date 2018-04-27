The authentication scheme used is based on [JWT](https://jwt.io/introduction/) and derived from the OAuth2 [RFC6749](https://tools.ietf.org/html/rfc6749).
The JWT Tokens contain only the userId, the creation time and the expiration time. They are signed using [HMAC-SHA512](https://en.wikipedia.org/wiki/HMAC) and passwords are hashed using [BCrypt](https://en.wikipedia.org/wiki/Bcrypt).

There exist 2 types of tokens: Access tokens and refresh tokens. The access token is short-lived and is used to access all API endpoints. The refresh token has a longer life-time and can be used to obtain a new access token if the old one has expired. The refresh tokens are also persisted in the database and are revoked upon refresh or logout.

The current implementation uses JWT tokens for both token types, however for the client the token type is irrelevant. The server may at any point replace the token formats as long as it still adheres to the authentication protocol defined hereafter.

The following is an example of the data encoded in each token:
```json
{
  "sub": "1",
  "iat": 1524643457,
  "exp": 1524644357
}
```

# 0: Endpoints
The authentication system exposes multiple endpoints:
* /auth/register
* /auth/login
* /auth/refresh
* /auth/logout
* /auth/usernameAvailable
* /auth/emailAvailable

# 1: Authentication Protocol
## 1.0: Login
The client contacts the authentication server with a POST-request to the `/auth/login` endpoint with the following payload:
```json
{
  "user":"test",
  "password":"password"
}
```
The `user`-field can hold either the username or the email address of the user. The password is sent to the server without encryption. (security of the communication channel is covered by HTTPS/TLS)

The authentication server will authenticate the user and - if the credentials are valid - respond with a token pair of the following structure:

```json
{
  "accessToken":"eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNTI0NjQzNDU3LCJleHAiOjE1MjQ2NDQzNTd9.5V7SlD3JYZCJ2W5mOvx9rcEfy4c8hrULuLeDQrG28mucHDu9mboRj7SL4aKbHccNyd4FgzNQUP8m2erPinwMjg",
  "refreshToken":"eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNTI0NjQzNDU3LCJleHAiOjE1MjQ2NDcwNTd9.ZX5JkcppU75cyQ4l7TCs-n4VuWiyuYXSOSleauVBBmi7LANlwYwqvivKvP5_tTbeLxrYglunU37xSbEsiipwng"
}
```

Note: while the two tokens look very similar they are actually distinct and incompatible. The API endpoints will reject the refresh token as invalid and the authentication endpoint will reject the access token as invalid.

### Error Codes
* `401 - Unauthorized`: the credentials were invalid
* `400 - Bad Request`: the request payload has an invalid structure

## 1.1: API Access
All API endpoints are protected and only accessible with proper authentication. Therefore in all API requests the client has to send its access token in the request header using the format:

```
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNTI0NjQzNDU3LCJleHAiOjE1MjQ2NDQzNTd9.5V7SlD3JYZCJ2W5mOvx9rcEfy4c8hrULuLeDQrG28mucHDu9mboRj7SL4aKbHccNyd4FgzNQUP8m2erPinwMjg
```

If the access token is ever rejected (error code `401 - Unauthorized`) it must be considered as expired. In this case the client must proceed to step _1.2: Token Renewal_ before repeating the request.

Note: Before issuing large requests (i.e. file upload) it is recommended to first test the access token by issuing a GET-request to the endpoint `/api/heartbeat`. If this fails with the error code `401 - Unauthorized`, the token has expired and must be refreshed. Testing the token using the `/api/heartbeat` endpoint does however _not_ guarantee that the token will be accepted in the subsequent requests as it may expire in between. Therefore proper expiration handling must be implemented for all requests.

### Error Codes
* `401 - Unauthorized`: The access token is missing, invalid or expired
  * if logged in, proceed to _1.2: Token Renewal_
  * otherwise proceed to _1.0: Login_

## 1.2: Token Renewal
If the access token ever expires a fresh one can be obtained as long as the refresh token is still valid. To obtain a new token pair, the client must issue a POST-request to the `/auth/refresh` endpoint and authenticate itself using the refresh token. The authentication is done in the same header format as used in step _1.1: API Access_.

The authentication server validates the refresh token and - if valid - respond with a new token pair analogous to the response in _1.0: Login_. The client must replace both its access token and its refresh token with the newly received ones. The server will immediately revoke the refresh token used. Therefore this token may no longer be used!

If the server responds with the error code `401 - Unauthorized` the refresh token as expired or has been revoked. In this case no recovery option exists. The user must log in again to obtain a new token pair.

### Error Codes
* `401 - Unauthorized`: the refresh token has expired or has been revoked. proceed to _1.0: Login_

## 1.3: Logout
If the client wishes to log out, it must simply discard both tokens locally. It should also contact the authentication server to immediately revoke the refresh token.

The client should always issue a POST-request to the `/auth/logout` endpoint and authenticate using its _refresh_ token. The server will then revoke the used refresh token.

If the logout process has been successful the server will respond with the following response:
```json
{
  "success":true,
  "message":"logout successful"
}
```

If the server responds with the error code `401 - Unauthorized` the refresh token has already expired or has been revoked and the user has therefore already been implicitly logged out.

### Error Codes
* `401 - Unauthorized`: refresh token invalid, already expired or revoked. Can be ignored.

# User Registration
## 2.0: Checking User Availability
To check if a given username is available, contact the authentication server with a GET request under the endpoint `/auth/usernameAvailable?username=...`. This will check if the username provided in the `username` GET-parameter is available and respond in the format:

```json
{ "available":true }
```
or
```json
{ "available":false }
```

### Error Codes
* `400 - Bad Request`: missing `username` parameter

## 2.1: Checking Email Availability
To check if a given email address is available, contact the authentication server with a GET request under the endpoint `/auth/emailAvailable?email=...`. This will check if the email address provided in the `email` GET-parameter is available and respond in the same format as _2.0: Checking User Availability_.

### Error Codes
* `400 - Bad Request`: missing `email` parameter

## 2.2: User Registration
The client contacts the authentication server with a POST-request to the endpoint `/auth/register` with the following payload:

```json
{
  "username":"test",
  "name":"Test User",
  "email":"test@test.com",
  "password":"password"
}
```

The authentication server will validate the inputs and - if the username and email are both available - create a user with the given information. If the registration completes successfully, the server will directly authenticate the newly created user and respond with a valid token pair as in _1.0: Login_.

### Error Codes
* `400 - Bad Request`: payload structure or content invalid or username/email already taken