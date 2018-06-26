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