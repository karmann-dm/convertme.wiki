# Welcome to the convertme wiki!

Here is basic list of REST API endpoints for using.

## Authentication and authorization
#### POST /api/auth/signup
Performs signing up a new user to the system. Request body pattern:

`{
"username": String,
"email": String,
"password": String
}`

#### POST /api/auth/signin
Performs signing in an existing user. Request body pattern:

`
{
"usernameOrEmail": String,
"password": String
}
`
## User profile
#### GET /api/user/profile
Performs request to the current user's profile. Requires no request body.

## Working with files
#### POST/api/files/upload
Uploads file to the server. Request body pattern:
`{ "file": File }` as multipart file.

#### GET /api/files/download
Downloads file from server. Request body pattern:
`{ "file": String }` as required file name.