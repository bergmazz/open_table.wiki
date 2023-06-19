
# Users

## Sign up
* As a new user(both unregistered and unauthorized), I want to be able to sign up for the website via a sign-up form that I can clearly access from the nav bar. 
### When I'm on the /signup page:
* I would like to be able to enter my email, username, phone number, first name, last name, and password on a form- a modal.
* I would like the website to log me in upon successful completion of the sign-up form.
* Upon sucessful login, I see that the login and sign up buttons are replaced by a profile icon.

### When I enter invalid data on the sign-up form:

* I would like validations I failed to pass to be displayed by each field, and not allow me to submit until all fields pass validation.

## Log in
* As a registered (but unauthorized) user, I want to be able to log in to the website via a log-in form.

### When I'm on the /login page:
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the log-in form.
### When I enter invalid data on the log-in form:
* I would like the website to inform me of the validations I failed to pass, and not allow me to submit until all fields pass validation.


## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clearly labeled button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

### When I'm on either the /signup or /login pages:
* I can click on a Demo User button to log me in and allow me access as a normal user.
* I can then test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want an easy to find log out button on the navigation bar.

### While on any page of the site:
* I can easily log out of my account from the navbar and be redirected to the homepage.

# Reservations

## Create a Reservation
* As a logged-in user, I want to be able to create a new reservation.
  * When I'm on the _"/new-reservation"_ page:
    * I can make and submit a new reservation

## View Reservations
* As a logged-in user, I want to be able to view a selection of all my created reservations and remaining reservation times.
  * When on _"/user/my-reservations"_:
    * I can view a list of all my upcoming reservations.
  * When on _"/restaurants/:id"_:
    * I can view a list of all remaining non-booked reservation times for that specific restaurant.
  * When on the home page _"/"_:
    * I can view the next three available reservation times on the individual restaurant cards featured.

* As a logged-out user, I want to be able to view a selection of all remaining reservation times.
  * When on _"/restaurant/:id"_:
    * I can view a list of all remaining non-booked reservation times for that specific restaurant.
  * When on the home page _"/"_:
    * I can view the next three available reservation times on the individual restaurant cards
* As a restaurant owner, I want to be able to view a selection of all booked reservations and remaining reservation times    
  * When on _"/my-restaurant/reservations"_: 
    * I can view all booked reservations.
  * When on _"/my-restaurant"_:
    * I can view all remaining reservation times for owned restaurant.

## Updating Reservations
* As a logged in user with an existing reservation, I want to be able to edit my reservation by clicking an Edit button associated with that reservation
  * When on _"/user/my-reservations"_:
    * I can click on "Edit my reservation" and make changes to my existing reservation and update to a different date or time.   

## Deleting Reservations
* As a logged-in user with an existing reservation, I want to be able to delete my reservation by clicking a "Cancel Reservation" button.
  * When on _"/user/my-reservations"_:
    * I can click "Cancel Reservation" to permanently delete a created reservation.
* As a logged-in owner of a restaurant, I want to be able cancel reservations by clicking a "Cancel Reservation" button.
  * When on _"/my-restaurant/reservations"_:
    * I can view and cancel a reservation made from other users
      * In case the restaurant have the close early unexpectedly.         

# Restaurant Reviews

## Create a Review
* As a logged-in user, I want to be able to create a review for a restaurant (as long as I'm not the owner of the restaurant and I have not left a review for this restaurant already).
  * When on the _"/restaurants/:id"_ page:
    * I can write and submit a review
      * So that I can share my thoughts about my experience at the restaurant.

## Viewing Reviews
* As a logged-in or logged-out user, I want to be able to view a selection of the restaurant's  most recent reviews
  * When on the _"/restaurants/:id"_ page:
    * I can view the ten most recently posted review for that restaurant.
      * So that I can read review myself and others have left.

## Updating Reviews
* As a logged-in user, I want to be able to edit my reviews by clicking the Edit button associated with the review.
  * When on the _"/restaurants/:id"_ page:
    * I can click an "Edit" button to make permanent changes to only the reviews I have posted.
      * So that I can fix any errors I make in my reviews or if I have changed my opinion about the restaurant.

## Deleting Reviews
* As a logged-in user, I want to be able to delete my reviews by clicking a "Delete" button associated with my review anywhere that the review appears.
  * When on the _"/restaurants/:id"_ page: 
    * I can click a "Delete" button to permanently delete a review I have posted.

# Restaurants

## Creating a Restaurant
* Users can submit a request to create a business
  * As a logged-in user, I want to be able to create a new restaurant.
    * When on _"/create-restaurant"_ page:
      * I can submit a request and fill out a form with details about the restaurant

## View Restaurants
* As a logged-in or logged-out user, I want to be able to view a list of all restaurants that are available for reservations.
  * When on the _"/restaurants"_ page:
    * I will see a list of all restaurants and browse available options.
      * When I select a restaurant, I will navigate to _"/restaurants/:id"_ to view the specific details of that restaurant
        * So I can view pictures, reviews, and contact information for the restaurant

## Remove a Restaurant
* As a logged-in user, I want to be able to delete an owned restaurant by clicking a "Delete" button on a page where I can manage my created restaurant.
  * When on the _"/my-restaurant"_ page:
    * I can click "Delete Restaurant" to permanently remove my restaurant.

# Favorite Restaurant

## Adding a Restaurant to saved list
* As a logged-in user, I want to be able to add restaurants I enjoy to an easily accessible list by clicking a heart button on a page.
  * When on _"/restaurants/:id"_ page:
    * I can click "Save Restaurant" to add it to my favorites
      * Clicking "Save Restaurant" changes the button's text to "Restaurant Saved" and adds the item to my favorite restaurants

## Viewing saved restaurants
* As a logged-in user, I want to be able to access my saved restaurants via a dropdown menu in the nav bar
  * When on any page and logged-in:
    * I can click on the profile icon from the nav bar, I will be able to see and click "my saved restaurants" from a dropdown to redirect to _"/my-saved"_
  * When on _"/my-saved"_:
    * I can see a list of restaurants that I have saved with a "Reserve Now" button next to each
    * Clicking any restaurant's tile outside of the reserve button redirects to _"/restaurants/:id"_

## Remove Restaurant from saved list
* As a logged-in user, I want to be able to remove items from my saved restaurants on the restaurant's page as well as from _"/my-saved"_ page
  * When on _"/restaurants/:id"_ page:
    * I can click "Restaurant Saved" to remove it from favorites 
      * Clicking "Restaurant Saved" changes the button's text to "Save Restaurant" and removes it from my saved restaurants list.