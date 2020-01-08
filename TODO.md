# Maintenance
- [ ] automate installation of backend dependencies (e. g. with requirements.txt)
- [ ] write new instructions in `backend/README.md`
- [ ] find a better name for our project :)
- [ ] create repo-badges

# Security
- [ ] use library for hashing and salting passwords \-\> e.g. [hashlib](https://docs.python.org/3/library/hashlib.html)
- [ ] use library for verifying login passwords
- [ ] implement auth_token system with [JWT](https://jwt.io/) (JSON Web Token)
    - [ ] issue new JWTs
    - [ ] verify JWTs
- [ ] make sure, [SQL-injections](https://www.w3schools.com/sql/sql_injection.asp) via route parameters are not possible
- [ ] deal with email confirmation

# API
- [ ] create [routes](https://github.com/leonardb2001/FlaskFileShare/wiki/Vorschlag-zur-API) with flask for API
- [ ] implement functions for checking permissions (reading route parameter and request headers of requests)
- [ ] make input and output data into the [right form](https://github.com/leonardb2001/FlaskFileShare/wiki/How-to-transfer-the-directory-structure%3F) \-\> e.g. with Python's built in [json](https://docs.python.org/3/library/json.html) package
- [ ] use functions from database and security group
- [ ] return appropriate [http status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

# Database
- [ ] create documentation about columns of user/file table (which user/file properties exist?)
- [ ] create methods (without defining flask routes) for:
    - [ ] searching user database
    - [ ] creating a new user
        - [ ] generating new ID
        - [ ] checking input integrity
        - [ ] parse provided JSON and read into database
    - [ ] deleting a user
    - [ ] get all files from user
    - [ ] adding a file
    - [ ] deleting a file

# Frontend
- [ ] create plan of different frontend routes
- [ ] create components with [MaterialUI](https://material-ui.com/) for:
    - [ ] login
    - [ ] profile
    - [ ] user search
    - [ ] file view
    - [ ] uploading new files
    - [ ] registering
    - ...
- [ ] make redux-resource "pipeline" work
- [ ] how to display files (.pdf, .mp4, ...)?