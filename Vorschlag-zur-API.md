1. `/api/v1/register`
    * POST:
        - in: username, pasword, email
        - out: `403` if username or email already take; `201` if successful

2. `/api/v1/get-auth-token`
    * GET:
        - in: username and password (or email and password?)
        - out: `200` with token for authentication