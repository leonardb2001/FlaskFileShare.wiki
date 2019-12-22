
1. `/api/v1/get-auth-token`
    * GET:
        - in: username and password (or email and password?)
        - out:
            - `401` if wrong credentials
            - `200` with token for authentication if successful

# User Resource

2. `/api/v1/users`
    * POST:
        - in: username, pasword, email
        - out: 
            - `403` if username or email already taken
            - `201` if successful
3. `api/v1/users/<username>`
    * DELETE: (?)
        - in: username, auth_token
        - out:
            - `401` if wrong credentials
            - `204` else

# File Resource

4. `/api/v1/users/<username>/files`
    * POST:
        - in: username, auth_token
        - out:
            - `401` if username matches the 
