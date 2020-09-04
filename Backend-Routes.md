# _HTML_
  * _GET /_
     * Renders home page
        * The home page includes a navigation bar with all features, as well as a footer with features

# _API Endpoints_

## users
  * _GET api/users/:id_
    * Returns a user based on a wildcard id.
  * _GET api/users_
    * sign-up for an account

## session
  * _POST api/session_
    * Login to your account
  * _DELETE api/session_
    * Logout of your account

## photos
  * _GET api/users/:id/photos_
    * Returns all photos associated to that userId
  * _GET api/photos/:id_
    * Returns an individual photo associated to a photo of that id, belonging to a certain user
  * _GET api/photos/_ 
    * Returns all photos in database, to show in the general feed

