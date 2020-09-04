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
  * Homepage/WelcomePageComponent

* /login
  * SessionFormComponent

* /signup
  * SessionFormComponent

* /dashboard
  * DashboardComponent

* /user/:id
  * UserComponent

* /user/:id/photo/:id
  * PhotoComponent