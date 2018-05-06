Numerous actions are tracked using a centralized notification system. This is essentially an audit-log of all significant changes to a firm, a case or a file. They can be requested in a paginated way for a specific user (see your own changes), a firm (everything that happend in a firm), a case (all changes to a case and its files) or a file (all changes to a specific file).

# 0: Endpoints
* [/api/user/changes (GET)](#11-user-changes)
* [/api/firm/changes (GET)](#12-firm-changes)
* [/api/case/{id}/changes (GET)](#13-case-changes)
* [/api/file/{id}/changes (GET)](#14-file-changes)

# 1: Reading Changes
Changes will always be returned sorted by time in descending order (i.e. the most recent change is always on the top).

All endpoints support pagination by adding the following 2 paramters to the URL:
* `page` -  the page to read
* `size` - the size of each page

When using these parameters, changes `page*size` to `(page+1)*size-1` will be returned. Without them _all_ changes will be returned.

All endpoints return a list of changes, where each change is provided in the following format:

```json
{
  "id": 7,
  "userId": 1,
  "firmId": 1,
  "caseId": 4,
  "fileId": 1,
  "type": "FILE_CREATED",
  "notes": null,
  "time": "1018-05-06T09:49:08.000+0000"
}
```

All notifications contain the `userId` of the user that did the change and the `firmId` of the affected firm. Case-level notifications also provide the `caseId` of the affected case and file-level notifications provide the `fileId` of the affected file as well as the `caseId` of the case the file resides in.

There exist various change types, including:
* CASE_CREATED
* CASE_MODIFIED
* FILE_CREATED
* FILE_MODIFIED
* FILE_VERSION_ADDED
* FILE_DELETED

# 1.1: User Changes
To get a list of the changes the current user did, contact `GET /api/user/changes`.

# 1.2: Firm Changes
To get a list of the changes done to the firm, its cases or files, contact `GET /api/firm/changes`.

# 1.3: Case Changes
**This endpoint requires authorization: CASE_READ**

To get a list of the changes done to a case and its files, contact `GET /api/case/{cid}/changes`.

### Error Codes
* `401 - Unauthorized` : The user is not authorized to read the case - and by extension its changes.
* `404 - Not Found`: The specified case does not exist in the firm.

# 1.4: File Changes
**This endpoint requires authorization: FILE_READ**

To get a list of the changes done to a file, contact `GET /api/file/{fid}/changes`.

### Error Codes
* `401 - Unauthorized` : The user is not authorized to read the file - and by extension its changes.
* `404 - Not Found`: The specified file does not exist in the firm.

