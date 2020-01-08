The API should be RESTful (python flask tutorial: [here](https://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)).

Three levels of permission (for now):
- everyone accessing our website (\*)
- every user that is logged in (\*\*)
- only the user that is owner of a file (\*\*\*)

This API grants every user reading access to all resources of all users and writing (and deleting) access to only the resource owner.

# Authentication
1. `/api/v1/auth_token/<username>`
    * GET (\*\*): (for getting auth\_token)
        - in: password
        - out:
            - `200` with JSON auth_token if credentials are valid
            - `404` if user does not exist
            - `401` else

# User Resource

2. `/api/v1/users`
    * GET (\*\*): (with query parameter e. g. `/api/v1/users?username=tommy&email=tommy@gmail.com&userid=9e32f25dab6c4d7f8bd54a4bfba9ccd9` for search, think about pagination)
        - in: userid/username?, auth_token
        - out:
            - `200` with JSON list if users (email, username) if auth_token is valid
            - `401` else
    * POST (\*):
        - in: username, password, email
        - out: 
            - `201` with userid
            - `403` if username or email already taken
3. `api/v1/users/<userid>`
    * DELETE (\*\*): (?)
        - in: userid, password
        - out:
            - `204` if password is valid for userid
            - `404` if username does not exist
            - `401` else

# File Resource

4. `/api/v1/users/<user-id>/files`
    * GET (\*\*):
        - in: auth_token
        - out:
            - `200` with JSON [directory structure](https://github.com/leonardb2001/FlaskFileShare/wiki/How-to-transfer-the-directory-structure%3F) if auth_token is valid
            - `404` if username does not exist
            - `401` else
    * POST (\*\*\*):
        - in: auth_token, path, name, type (file or directory), (optionally) file binary
        - out:
            - `201` with file id if username in route matches user that is trying to post and auth_token is valid
            - `404` if username does not exist
            - `401` else

5. `/api/v1/users/<userid>/files/<file_id>`
    * GET (\*\*):
        - in: auth_token
        - out:
            - `200` with file if auth_token is valid
            - `404` if userid or file_id do not exist
            - `401` else
    * DELETE (\*\*\*):
        - in: auth_token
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

DELETE
- `204`: successful (but no content)
- `401`: unauthorized
- `404`: not found

