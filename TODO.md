# Security
- implement user authentication with [JWT](https://jwt.io/) (JSON Web Token)
- create https connections
- deal with email confirmation?

# API
- create [routes](https://github.com/leonardb2001/FlaskFileShare/wiki/Vorschlag-zur-API) with flask for API
- implement functions for checking permissions (reading route parameter and request headers of requests)
- make input and output data into the right form
- use functions from database and security group
- return appropriate [http status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

# Database
- create documentation about columns of user/file table (which user/file properties exist?)
- create methods (without defining flask routes) for:
    - searching user database
    - creating a new user
    - deleting a user
    - get all files from user
    - adding a file
    - deleting a file

# Frontend
- create plan of different frontend routes
- create components with [MaterialUI](https://material-ui.com/) for:
    - login
    - profile
    - user search
    - file view
    - uploading new files
    - registering
    - ...
- make redux-resource "pipeline" work