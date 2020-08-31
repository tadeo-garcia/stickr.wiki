The app components will have the following structure:

* Root
  * Browser Router
    * Provider
      * App
        * NavBar
        * Main
        * Footer    

The following will render in the App between NavBar and Footer:

* /
  * Homepage/WelcomePage

* /login
  * SessionForm

* /signup
  * SessionForm

* /home
  * Dashboard

* /user/:id
  * UserComponent

* /user/photo/:id
  * PhotoComponent