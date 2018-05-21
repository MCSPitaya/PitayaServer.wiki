The file limit is 100MB per file currently.

# 0: Endpoints
The relevant endpoints when working with files are:
* [/api/case/{case_id}/files (GET)](#11-list-files)
* [/api/file/{file_id} (GET)](#12-get-file-information)
* [/api/file/{file_id} (PATCH)](#13-update-file-information)
* [/api/file/{file_id}/addToCase/{case_id}](#14-add-to-second-case)
* [/api/case/{case_id}/file (POST)](#21-add-files)
* [/api/file/{file_id}/content (GET)](#22-download-files)
* [/api/file/{file_id}/content (PATCH)](#23-update-file-contents)
* [/api/file/{file_id} (DELETE)](#24-delete-file)

# 1: Metadata Operations

## 1.1: List Files
**This endpoint requires authorization: CASE_READ**

To get a list of all the files within a case, contact `GET /api/case/{case_id}/files`. The server will respond with a list of all the files in the case, the user has access to. If a user has access to a file is determined by checking for each file, if the user has authorization **FILE_READ** for that file.
Each list element will have the following format:

```json
{
  "id":4,
  "name":"test.jpg",
  "created":"2018-05-04T22:21:02.000+0000",
  "modified":"2018-05-04T22:21:02.000+0000",
  "revisions":2,
}
```
### Error Codes
* `404 - Not Found` : There exists no case with the given `case_id` in the current firm.
* `403 - Forbidden` : The user has no authorization to read the case with the given `case_id`.

## 1.2: Get File Information
**This endpoint requires authorization: FILE_READ**

To get detailed information about a specific file, contact `GET /api/file/{file_id}`. The server will - if the user is authorized to read the file - respond in the following format:

```json
{
  "id":1,
  "name":"test.jpg",
  "revisions":3,
  "created":"2018-05-04T22:21:02.000+0000",
  "modified":"2018-05-04T22:21:02.000+0000",
  "createdBy":{...},
  "modifiedBy":{...},
  "cases":{...}
}
```

The nested objects for the fields `createdBy` and `modifiedBy` contain the user information of the user who created the file and the user who last edited the file. This user information is formatted as in [[User and Firm API#10-user-information]]. If the `revisions` field is `0`, all file revisions were deleted and only the metadata remains on the server.

The nested object `cases` contains a list of all the cases that are readable by the current user and to which the file belongs to. The format of each entry is the same as for the [case list](Case-API#1-case-list).

### Error Codes
* `404 - Not Found` : There exists no file with the given `file_id` in the current firm.
* `403 - Forbidden` : The user has no authorization to read the requested file.

## 1.3: Update File Information
**This endpoint requires authorization: FILE_EDIT**

To update the file information for a specific file, contact `PATCH /api/file/{file_id}` with the following payload:

```json
{
  "name": "filename.pdf"
}
```

The server will then - if authorized - update the file information.

### Error Codes
* `400 - Bad Request` : The request payload was invalid.
* `404 - Not Found` : There exists no file with the given `file_id` in the current firm.
* `403 - Forbidden` : The user has no authorization to update the file information.

## 1.4: Add To Second Case
**This endpoint requires authorization: FILE_EDIT, CASE_CREATE_FILE**

To add an existing file to a second (or n-th) case, contact `POST /api/file/{file_id}/addToCase/{case_id}` with `file_id` being the id of the file to be added to another case and `case_id` being the target case the file should be added to.

### Error Codes
* `404 - Not Found` : There exists no file with the given `file_id` or case with the given `case_id` in the firm.
* `403 - Forbidden` : The user misses the authorization `FILE_EDIT` on the referenced file or `CASE_CREATE_FILE` on the referenced case.
* `400 - Bad Request` : The file is already a member of the referenced case.

# 2: File Operations
## 2.1: Add Files
**This endpoint requires authorization: CASE_CREATE_FILE**

To create a new file in a case, contact `POST /api/case/{case_id}/file`. The encoding has to be set to `multipart/form-data` with key `file` and value `(filename)`. File names have to be unique per case.

### Error Codes
* `404 - Not Found` : There exists no case with the given `case_id` in the firm.
* `403 - Forbidden` : The user has no authorization to add new files to the given case.

## 2.2: Download Files
**This endpoint requires authorization: FILE_READ**

To download the _newest_ revision of a given file, contact `GET /api/file/{file_id}/content`. The server will - if the user is authorized - respond by sending the binary data of the file. The filename will be sent in the header as:
```
Content-Disposition: attachment; filename=example.pdf
```

### Error Codes
* `404 - Not Found` : There exists no file with the given `file_id` in the firm.
* `403 - Forbidden` : The user is not authorized to read the requested file.

## 2.3: Update File Content
**This endpoint requires authorization: FILE_MODIFY**

To create a new revision of an existing file, contact `PATCH /api/file/{file_id}/content`. The request format is identical to that in [2.1: Add Files](#21-add-files). This will not delete older revisions of the file.

### Error Codes
* `404 - Not Found` : There exists no file with the given `file_id` in the firm.
* `403 - Forbidden` : The user has no authorization to create new file revisions for the given file.

## 2.4: Delete File
**This endpoint requires authorization: FILE_DELETE**

To delete all revisions of a file, contact `DELETE /api/file/{file_id}`. All file contents will be removed but the file metadata is kept for traceability.

### Error Codes
* `404 - Not Found` : There exists no file with the given `file_id` in the firm.
* `403 - Forbidden` : The user has no authorization to delete the file.