# 0: Endpoints

* [/api/case (GET)](#1-case-list)
* [/api/case (POST)](#2-creating-cases)
* [/api/case/{id} (GET)](#3-case-details)
* [/api/case/{id} (PATCH)](#4-updating-case-details)

# 1: Case List
To get a list of all cases of the firm that are readable by the current user, contact `GET /api/case`.
The server verifies for each case, if the user has the authorization **CASE_READ**. Cases where this authorization is missing will not be listed. The server will respond with a list of case summaries, where each one is in the format:

```json
{
  "id":4,
  "number":"t001",
  "title":"Test Case",
  "created":"2018-05-04T22:21:02.000+0000",
  "modified":"2018-05-04T22:21:02.000+0000"
}
```

The two timestamps `created` and `modified` are _always_ provided as [UTC](https://en.wikipedia.org/wiki/UTC) time.

# 2. Creating Cases
**This endpoint requires authorization: FIRM_CASE_CREATE**

To create a new case, contact `POST /api/case` with the following request payload:
```json
{
  "courtId":...,
  "title":...,
  "number":...,
  "description":...
}
```

### Error Codes
* `400 - Bad Request` : The payload was invalid.
* `403 - Forbidden` : The user is missing authorization to create new cases.

# 3. Case Details
**This endpoint requires authorization: CASE_READ**

To get the case details, contact `GET /api/case/{id}`, where `id` is the case id. The server will - if the user is authorized to read that case - respond in the following format:

```json
{
  "id":1,
  "number":"t001",
  "title":"Test Case",
  "description":null,
  "created":"2018-05-04T22:21:02.000+0000",
  "modified":"2018-05-04T22:21:02.000+0000",
  "createdBy":{...},
  "modifiedBy":{...}
}
```

The nested objects for the fields `createdBy` and `modifiedBy` contain the user information of the user who created the case and the user who last edited the case (note: editing files within a case does not edit the case itself. Only modifying the case meta-data counts as modifying the case). This user information is formatted as in [[User and Firm API#10-user-information]].

### Error Codes
* `404 - Not Found` : The current firm has no case with the given `id`.
* `403 - Forbidden` : The current user has no authorization to read the case with the given `id`.

# 4. Updating Case Details
**This endpoint requires authorization: CASE_MODIFY**

To update case details, issue a request of the format:
```json
{
  "courtId":...,
  "title":...,
  "number":...,
  "description":...
}
```
Fields that should remain unchanged can be set to `null` or skipped completely.

### Error Codes
* `404 - Not Found` : The current firm has no case with the given `id` or there exists no court with the given `courtId`.
* `403 - Forbidden` : The current user has no authorization to modify the case with the given `id`.