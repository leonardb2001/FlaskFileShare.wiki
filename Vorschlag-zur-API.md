
Three levels of permission (for now):
- everyone accessing our website (\*)
- every user that is logged in (\*\*)
- only the user that is owner of a file (\*\*\*)

This API grants every user reading access to all resources of all users and writing (and deleting) access to only the resource owner.

# Authentication
1. `/api/v1/auth_token`
    * GET (\*\*): (for getting auth\_token)
        - in: username, password
        - out:
            - `200` with JSON auth_token if credentials are valid
            - `404` if user does not exist
            - `401` else

# User Resource

2. `/api/v1/users`
    * GET (\*\*): (with query parameter e. g. `/api/v1/users?username=tommy&email=tommy@gmail.com&user-id=9e32f25dab6c4d7f8bd54a4bfba9ccd9` for search, think about pagination)
        - in: username, auth_token
        - out:
            - `200` with JSON list if users (email, username) if auth_token is valid
            - `401` else
    * POST (\*):
        - in: username, password, email
        - out: 
            - `201` with username and/or user location if successful
            - `403` if username or email already taken
3. `api/v1/users/<user-id>` OR `api/v1/users/<username>`
    * DELETE (\*\*): (?)
        - in: user-id/username, password
        - out:
            - `200` if auth_token is valid
            - `404` if username does not exist
            - `401` else

# File Resource

4. `/api/v1/users/<username>/files`
    * GET (\*\*):
        - in: username, auth_token
        - out:
            - `200` with JSON directory structure if auth_token is valid
            - `404` if username does not exist
            - `401` else
    * POST (\*\*\*):
        - in: username, auth_token, file path, file name, file
        - out:
            - `201` with file id if username in route matches user that is trying to post and auth_token is valid
            - `404` if username does not exist
            - `405` if right user and right credentials but filename already exist in that folder (or file is too big)
            - `401` else

5. `/api/v1/users/<user-id>/files/<file_id>` OR `/api/v1/users/<username>/files/<file_id>`
    * GET (\*\*):
        - in: username, auth_token
        - out:
            - `200` with file if auth_token is valid
            - `404` if username or file_id do not exist
            - `401` else
    * DELETE (\*\*\*):
        - in: username, auth_token
        - out:
            - `204` if username in route matches user that is trying to delete and auth_token is valid
            - `404` if username or file_id do not exist
            - `401` else

----

## Status Codes
GET
- `200`: OK
- `401`: unauthorized
- `404`: not found

POST
- `201`: created
- `401`: unauthorized
- `403`: forbidden
- `404`: not found
- `405`: method not allowed

DELETE
- `204`: successful (but no content)
- `401`: unauthorized
- `404`: not found

