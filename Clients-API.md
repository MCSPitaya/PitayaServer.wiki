# 0. Endpoints
  - [/api/client (GET)](#11-client-list)
  - [/api/client (POST)](#12-create-client)
  - [/api/client/{client_id} (GET)](#13-get-client)
  - [/api/client/{client_id} (PATCH)](#14-edit-client)

# 1. Client Information
## 1.1 Client List
To get a list of all the clients of a specific firm, contact `GET /api/client `. This will respond with information about the clients in the following format:

```json
[
  {
    "id": 1,
    "firstName": "Bob",
    "lastName": "Client",
    "street": "Testweg",
    "number": "12",
    "zipCode": "3000",
    "city": "Bern",
    "tel": "+41765751472",
    "email": "test@test.com"
  },
  ...
]
```

## 1.2 Create Client
To create a new client, contact `POST /api/client` with the following payload:

```json
{
    "firstName" : "Peter",
    "lastName" : "Müller",
    "street" : "Dornacherstrasse",
    "number" : "19a",
    "city" : "Basel",
    "zipCode" : "4053",
    "telNumber" : "+41793049382",
    "email" : "peter.mueller@hotmail.com"
}
```

All the information except `telNumber` and `email` are required and need to be provided in the request.

## 1.3 Get Client
To get information about a single client, contact `GET /api/client{client_id}`. This will respond with information about the client in the following format:

```json
{
  "id": 2,
  "firstName": "Adam",
  "lastName": "Müller",
  "street": "Dornacherstrasse",
  "number": "19a",
  "zipCode": "4053",
  "city": "Basel",
  "tel": "+41793049382",
  "email": "peter.mueller@hotmail.com"
}
```

## 1.4 Edit Client
To edit client information, contact `PATCH /api/client/{client_id}` and include the information you want to change in the payload:

```json
{
    "city" : "Basel"
}
```