## [Return Home](https://github.com/alkezz/API-project/wiki)

# User Authentication
* New Users to the site can register an account using an email/username and providing a password. Validation handlers take care of the data being passed in, if the data is invalid, it will respond with error messages to appropriately fix the invalid data.
* New users to the site can also make use of a demo user to get full functionality of the app without having to sign up.
* A user already in the database can fetch their spots they created as well as their bookings and reviews for that specific user.
* If a user is not logged in, there will be limited functionality. You will not be able to create a spot, booking, review etc and some endpoints might be forbidden
* Once a user logs in, they will be redirected to the home page "/" and login functionality will be disabled until user has logged out
* Users can log out of their accounts at anytime and be redirected back to the home page "/"

# Spots
* The landing page will be a list of all the spots currently in the database. You can interact with each spot to go to that specific spots page.
* There is limited functionality with spots depending if you are logged in or not. Logged in users can see all the spots in the database, see spots owned by the user, create, delete, and edit spots owned by the user. A user not logged in will only be able to see all the spots and specific spots by id
* Spots are required to have a name, location (country, state, city, address, zip code) price, description, and a preview image.
* For latitude and longitude Google Maps API will take care of returning those values for a spot so the user doesn't have to
* A Spot will have an average star review

# Reviews
* Each user can leave a review for each spot. Users can not leave multiple reviews for the same spot.
* Reviews are graded on a 1-5 scale, 5 being the best. These reviews are averaged out so users can see the average star rating of each spot
* A Review will have an id and an owner Id that will be automatically filled in, users are required to add a description of the review as well as the rating. Images are not necessary but can be included.
* Images included in the review will be shown, and there is a max of 10 images allowed for each review. If you have 10 pictures a validation error will be thrown letting you know you've exceeded the amount of images allowed.
* A user logged in can retrieve all reviews written by that specific user.

## Bookings
* A User can create a booking for a spot, if a user has already booked those dates or the date is invalid an error will be sent and handled.
* A user can edit their booking at any time unless the end date of that booking already passed, in that case an error will also be sent and handled.
* A user can retrieve bookings they've made as well as retrieve bookings other people made **IF** they own the spot for that booking.
* A booking can be deleted if the review belongs to the current user **OR** the spot being booked is owned by the user.

# Future Features that might be added!
## User/host profiles
* A User can navigate to their profile and edit certain features such as profile picture and location as well as listing out their spots, past bookings, and reviews
* Host profiles can be "Super hosts" who have 