### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Super User

* As a Super User, I have extra privileges not given to public user accounts.
  * If I login as the Super User,
    * I have the ability to add/edit/delete Poker Rooms.
      * Limiting this privilege is crucial to maintain a curated list.
    * I can also view all of the Poker Rooms I have added within my own profile page.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and distinct button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the main homepage.
      * So that I can easily log out to keep my information secure.

### Reviews
* As an unregistered and unauthorized user, I would like the ability to read reviews on various Poker Rooms.
  * If I click a certain Poker Room that's listed on the main page:
    * I will see details about that particular Poker Room and below it, a list of all the reviews which have been posted by other authorized users.
      * One must be a registered user in order to add reviews.
      * One does not have to be a registered user to read reviews.

### Poker Rooms
* As an unregistered and unauthorized user, I would like the ability to examine details on various Poker Rooms.
  * If I click a certain Poker Room that's listed on the main page:
    * I will see details about that particular Poker Room:
      * One must be an Administrator/SuperUser (see User Story above for Super User) in order to add a Poker Room to the site.
      * One does not have to be a registered user to read details on Poker Rooms.