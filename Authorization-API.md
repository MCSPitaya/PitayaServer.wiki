Pitaya provides an elaborate authorization system to allow flexible user rights management taylored to the specific needs of each customer. Pitaya uses a notion of _AuthCodes_ that represent the authorization to perform a specific action. These _AuthCodes_ can be grouped together to create _Profiles_.

There exist 3 types of AuthCodes:
* Firm-Codes: These codes protect actions on the firm-level
* Case-Codes: These codes protect actions on the case-level
* File-Codes: These codes protect actions on the file-level

All 3 types of codes can be given to individual users on the user level. For case- and file-codes these user-level codes form a sort of _default_ codes to apply if nothing else is defined. Additionally on case- and file-codes can be defined per user on the case-level. In that case these case-level codes override the user-level codes. Lastly on the file-level the file-codes can once again be specified per user. In that case the file-level codes override both the user- and case-level codes.

In summary the authorization algorithm can be described in the following 3 pseudo-code routines:

```
authorize(user) {
  test(user.codes);
}

authorize(user, case) {
  if (case.codes != null) {
    test(case.codes);
  } else {
    test(user.codes);
  }
}

authorize(user, file) {
  if (file.codes != null) {
    test(file.codes);
  } else if (file.case.codes != null) {
    test(file.case.codes);
  } else {
    test(user.codes);
  }
}
```

# 0: Endpoints
* [/api/user/rights (GET)](#11-user-rights)
* [/api/user/rights/case/{id} (GET)](#12-user-case-rights)
* [/api/user/rights/file/{id} (GET)](#13-user-file-rights)
* [/api/user/{uid}/rights (GET)](#21-user-rights)
* [/api/user/{uid}/rights/case/{cid} (GET)](#22-user-case-rights)
* [/api/user/{uid}/rights/file/{fid} (GET)](#23-user-file-rights)
* [/api/user/{uid}/rights (PATCH)](#31-updating-user-rights)
* [/api/user/{uid}/rights/case/{cid} (PATCH)](#32-updating-user-case-rights)
* [/api/user/{uid}/rights/file/{fid} (PATCH)](#33-updating-user-file-rights)

# 1: Reading your own Rights
Each user is capable of reading his owh auth-codes on all 3 levels. This can e.g. be used by the client to enable/disable funcations that are not usable by a specific user. For the following 3 endpoints the response will always be of the format:

```json
{
  "explicit": {
    "firm": [...],
    "file": [...],
    "case": [...]
  },
  "implicit": {
    "firm": [...],
    "file": [...],
    "case": [...]
  }
}
```

The `explicit` codes are those that are stored explicitly in the database. The `implicit` codes also include those that are granted to the user through code inheritance and profiles. For user-level requests all 3 categories of codes are returned, for case-level reqeuests the `firm` entries are skipeed, and file-level requests only return the `file`-codes.

## 1.1: User Rights
To get a list of all auth-codes defined on the user-level of the current user, contact `GET /api/user/rights`.

## 1.2: User Case Rights
To get a list of all auth-codes defined on the case-level for the current user and a given case, contact `GET /api/user/rights/case/{case_id}`.

### Error Codes
* `404 - Not Found` : There exists no case with the given `case_id` in the firm.

## 1.3: User File Rights
To get a list of all auth-codes defined on the file-level for the current user and a given file, contact `GET /api/user/rights/file/{file_id}`.

### Error Codes
* `404 - Not Found` : There exists no file with the given `file_id` in the firm.

# 2: Reading the Rights of other Users in the Firm
The responses for the following 3 endpoints are all formatted identically to those in _1: Reading your own Rights_.

# 2.1: User Rights
**This endpoint requires authorization: FIRM_READ_ROLES**

To get a list of all auth-codes of a specific user, contact `GET /api/user/{uid}/rights`.

### Error Codes
* `401 - Unauthorized` : The user has no authorization to read auth-codes of other firm members.
* `404 - Not Found` : There exists no user with the given `uid` in the firm.

# 2.2: User Case Rights
**This endpoint requires authorization: CASE_READ_ROLES**

To get a list of all auth-codes of a specific user and a given case, contact `GET /api/user/{uid}/case/{cid}`.

### Error Codes
* `401 - Unauthorized` : The user has no authorization to read auth-codes of other firm members in the current case.
* `404 - Not Found` : The specified user or case does not exist in the firm.

# 2.3: User File Rights
**This endpoint requires authorization: FILE_READ_ROLES**

To get a list of all auth-copdes of a specific user and a given file, contact `GET /api/user/{uid}/file/{fid}.

### Error Codes
* `401 - Unauthorized` : The user has no authorization to read the auth-codes of other firm members in the current file.
* `404 - Not Found` : The specified user or file does not exist in the firm.

# 3: Updating the Rights of other Firm Members
The following 3 endpoints all require a payload of the following structure:

```json
{
  "codes": ...
}
```

Here `codes` is a string containing comma-separated auth-codes (_without_ spaces!)
## 3.1: Updating User Rights
**This endpoint requires authorization: FIRM_CHANGE_ROLES**

To update the auth-codes of another user, contact `PATCH /api/user/{uid}`.

### Error Codes
* `400 - Bad Request` : The payload is invalid or the user tries to change his own rights.
* `401 - Unauthorized` : The user is not authorized to update the rights of firm members.
* `404 - Not Found` : The specified user does not exists in the firm.

## 3.2 Updating User Case Rights
**This endpoint requires authorization: CASE_CHANGE_ROLES**

To update the auth-codes of another user in a specific case, contact `PATCH /api/user/{uid}/case/{cid}`.

### Error Codes
* `400 - Bad Request` : The payload is invalid or the user tries to change his own rights.
* `401 - Unauthorized` : The user is not authorized to update the rights of firm members in the specified case.
* `404 - Not Found` : The specified user or case does not exists in the firm.

## 3.3 Updating User File Rights
**This endpoint requires authorization: FILE_CHANGE_ROLES**

To update the auth-codes of another user in a specific file, contact `PATCH /api/user/{uid}/file/{fid}`.

### Error Codes
* `400 - Bad Request` : The payload is invalid or the user tries to change his own rights.
* `401 - Unauthorized` : The user is not authorized to update the rights of firm members in the specified file.
* `404 - Not Found` : The specified user or file does not exists in the firm.