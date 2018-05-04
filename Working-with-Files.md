The file limit is 100MB per file currently.

# 0: Endpoints
The relevant endpoints when working with files are:
* /api/case/{case_id}/files
* /api/case/{case_id}/file
* /api/file/{file_id}
* /api/file/{file_id}/content

# 1: Metadata Operations

## 1.1: List Files
A list of all files for a specific case can be requested by sending a GET HTTP request to the endpoint `/api/case/{case_id}/files`.

## 1.2: Get File Information
Information about a file can be requested by sending a GET HTTP request to the endpoint `/api/file/{file_id}`. 

If the `revisions` field is `0`, all file data was deleted and only the metadata for this file exists on the server.

## 1.3: Update File Information
Information about a file can be updated by sending a PATCH HTTP request to the endpoint `/api/file/{file_id}` with the payload:
```json
{
  "name": "filename.pdf"
}
```
This example request would change the file name to "filename.pdf".

# 2: File Operations
## 2.1: Add Files
Files can be added to an existing case using a POST HTTP request to the endpoint `/api/case/{case_id}/file` (set encoding to: `multipart/form-data` and set key : `file` , value: `exampleFile.pdf `).

File names have to be unique case internally. 

## 2.2: Download Files
Files can be downloaded by sending a GET HTTP request to the endpoint `/api/file/{file_id}/content`. The server will respond by sending the binary data of the file. The file name can be found in the header `Content-Disposition : attachment; filename=exampleFile.pdf`.

The most recent version of a specific file will be downloaded.

## 2.3: Update File Content
New versions of an existing file can be updated by sending a PATCH HTTP request to the endpoint `/api/file/{file_id}/content` (set encoding to: `multipart/form-data` and set key : `file` , value: `exampleFile.pdf`).

This will not delete older versions of a file, but add a new revision to the existing file. 

## 2.4: Delete File
Files can be deleted by sending a DELETE HTTP request to the endpoint `/api/file/{file_id}`.

This will remove all the revisions of a specific file. Metadata is kept for traceability. 