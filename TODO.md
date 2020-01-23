### Flask Password Authentication
- [ ] create function for salting and hashing passwords (with library like [py-bcrypt](https://pypi.org/project/bcrypt/))
- [ ] look at [flask_httpauth](https://flask-httpauth.readthedocs.io/en/latest/)
- [ ] use `HTTPBasicAuth` for password authentication (example in `testserver.py`)
- [ ] create function for `login.verify_password` [decorator](https://www.python-course.eu/python3_decorators.php)

### Flask Token Authentication
- [ ] create function for generating new [JWTs](https://jwt.io/)
- [ ] look at [flask_httpauth](https://flask-httpauth.readthedocs.io/en/latest/)
- [ ] use `HTTPTokenAuth` for token authentication (example in `testserver.py`)
- [ ] create function for `auth.verify_token` [decorator](https://www.python-course.eu/python3_decorators.php)
- [ ] create GET `/api/v1/auth_token` route

### User Routes (Clemens)
- [ ] have a look at a [Flask REST API Tutorial](https://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)
- [ ] create functions for all routes dealing with users ([Vorschlag zur API](https://github.com/leonardb2001/FlaskFileShare/wiki/Vorschlag-zur-API))
- [ ] test your API e. g. with `curl` in the command line (example in `testserver.py`)
- [ ] [create unittests (for example like [so](https://flask.palletsprojects.com/en/0.12.x/testing/))]

### File Routes (Jan) 
- [ ] have a look at a [Flask REST API Tutorial](https://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)
- [ ] create functions for all routes dealing with files ([Vorschlag zur API](https://github.com/leonardb2001/FlaskFileShare/wiki/Vorschlag-zur-API))
- [ ] test your API e. g. with `curl` in the command line (example in `testserver.py`)
- [ ] [create unittests (for example like [so](https://flask.palletsprojects.com/en/0.12.x/testing/))]

### Database (Leonard)
- [X] create User and File classes (outside of database code)
- [ ] ~append fileid to children list of parent when adding new file~ (obsolete)
- [X] delete files recursively when deleting an folder
- [ ] ~delete fileid from parent's children when deleting a file~ (obsolete)
- [X] create function to insert (enough) test data into database
- [X] put all database code into separate directory (new package?)
- [X] deal with SQL injections
- [ ] test all database functions manually
- [ ] test, improve and integrate the new sql code in `doc/ffs.sql` (database branch)
- [ ] how do real files get saved and retrieved on the backend?
- [ ] unit test the database package


### Frontend 1 (Benni)
- [ ] read a [react tutorial](https://reactjs.org/tutorial/tutorial.html) and a [MaterialUI Tutorial](https://www.freecodecamp.org/news/meet-your-material-ui-your-new-favorite-user-interface-library-6349a1c88a8c/)
- [ ] create landing page (for Home component) with links for signing in (Login) and signing up (Register)
- [ ] better desgin for Login component
- [ ] create Register component
- [ ] create an Upload component

### Frontend 2 (Oliver)
- [X] create redux/saga pipeline
- [X] connect frontend to test backend
- [X] include material ui into project
- [x] create navigation bar
- [ ] unittest File and User
- [ ] use table in file view component
- [ ] set axios timeout/count
- [ ] how do real file get saved on the backend
- [X] make redux "interface" easier to use (actionCreators, real parameters in saga)
- [ ] create component for an overview over user account/files
- [X] create File view component
- [X] organize backend directory structure (tests)
- [ ] connect frontend to real backend
- [ ] test frontend with bad "internet connection"
- [ ] deal with upload of file together with metadata

### Bonus
- [ ] find a better name for the project
- [ ] how to authenticate both with email or username?
- [ ] implement email verification
- [ ] implement password reset/change
- [ ] work on ways to extend user profile (profile picture, info/description, ...)