## Working with files
#### POST/api/files/upload
Uploads file to the server. Request body pattern:
`{ "file": File }` as multipart file.

#### GET /api/files/download
Downloads file from server. Request body pattern:
`{ "file": String }` as required file name.