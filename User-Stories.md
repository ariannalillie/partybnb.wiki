## **LOGIN**

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### Questions

* **Will the user enter a username or an email address to login?**
The user will enter an email address and password.

* **What routes should we use for login?**
The route is '/login'.

* **Where should the user be redirected after successfully logging in?**
The user should be redirected to the home page ('/'), which will have venue locations that can be booked.

* **What happens if the user doesn't exist yet?**
They should still be able to view the home page, but they can't log in or access any bookings.<br />

* **What happens if the user enters the wrong password?**
The user will get an error message that says 'Incorrect login information' and will not be logged in.

* **Should logging in use session-based or use token-based authentication?**
Logging in uses token-based authentication.

* **Should this include allowing a user to reset their password?**
Not for now.

### Acceptance Criteria
**Given** that I'm a logged-out user:

1. When I enter a correct user name and password, I am logged in and redirected to '/', where I can view available venues to book.
1. If I enter an incorrect password, I am given the message 'Incorrect login information' and not logged in.
1. If I am trying to access something that I do not have authorization for, I am redirected to '/login', which also has a link to 'sign up' in the event that I do not have an account.

<br>

## **SIGNUP**

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access Partybnb**.

### Questions

* **Will the user enter a username and an email address to signup?**
The user will enter a username and email address to sign up.

* **Will we confirm their password during signup?**
Yes, we will confirm their password during signup.

* **What routes should we use for signup?**
The route will be '/sign-up'.

* **Where should the user be redirected after signup?**
The user is redirected to '/'.

* **What happens if the user with the username or email already exists?**
The user gets the error message 'Email already exists.'

* **What happens if the user enters the wrong password confirmation?**
The user gets the message 'Passwords do not match. Please enter matching password to confirm.'

### Acceptance Criteria

**Given** that I'm a user who has not signed up yet:

1. When I enter a valid email address and password with matching password confirmation, I register for Partybnb and am redirected to '/'.
1. If I enter an email address that already exists in the system, I am given the error message 'Email already exists.'
1. If I enter a password in the confirmation field that does not match, I am given the error message 'Passwords do not match. Please enter matching password to confirm.'

## **DEMO USER**

As a **Demo User**, I would like to have **full access to the features of the website** in order to have a full understanding of what the **application** is capable of.

### Questions

* **What can a Demo User do?**
A demo user can use all of the features of Partybnb.

* **Does a Demo User have to sign up?**
No, a Demo User does not have to sign up.

* **What is the goal of setting up a Demo User feature?**
The goal of setting up a Demo User feature is to offer the complete experience of Partybnb without a user having to register.

* **Will we have a Demo User button?**
Yes, we will have a Demo User button.

### Acceptance Criteria

**Given** that I am a Demo User:

1. When I click the Demo User button, I am logged in to the Demo User account.
1. When I explore the Partybnb website, I am able to experience all of the features that it has to offer.

## **LOGOUT**

As a **logged-in user**, I want to **logout via a button on the navigation bar**, so that I can **hide my account information from the rest of the users on this device.**

### Questions

* **How do I logout as a logged-in user?**
I click the 'log out' button.

* **Where will the user be redirected after logging out?**
The user will be redirected to '/'.

### Acceptance Criteria

**Given** that I am a Logged In User:

1. **When** I am viewing any page
<br>**Then** I will be able to locate the logout button in the navigation bar.

## SEARCH
Given that I am a **logged in or logged out user**, I would like to search the website for available venues to book in my area.

### Questions
* **How do I search the website?**
I click in the search bar on the home page and enter the name of the city that I would like to book a venue in.

* **Will I be able to search by time frame?**
Not for now.

* **Can I use a fuzzy search?**
Initially, I will not be able to use a fuzzy search. That might be a bonus feature.

* **Can I specify a mile radius?**
No, search will only be by city.

* **How do I use the map (bonus)?**
I click on the location with its price in order to view the listing.

### Acceptance Criteria
1. When I click on the search bar, enter my correctly-spelled city name, and click 'search' or press enter, I am sent to a listing page at '/listings' that lists all of the venues in that city.
1. If there are no venues (or I did not spell the city name correctly) I am given the message 'Sorry, no listings'.

## LISTINGS
Given that I am a **logged in or logged out user**, I would like to be able to view listings for available venues in a specific city.

### Questions
* **What routes should we use for Listings?**
We will use the route '/listings'.

* **What information will we display?**
We will display a single "showcase" photo, title, star rating, price, number of guests allowed, and a summary of amenities for each listing, arranged in a list. (Bonus) They will be displayed next to a map of the area.

* **Will results be filtered?**
Results will be displayed by most recently entered. (Bonus) Results can also be filtered by price.

### Acceptance Criteria
1. When I enter a valid search, I will be sent to '/listings' and see a list of available venues to book in the city that I entered.
1. I will see results filtered by the most recently entered venues.
1. When I click on the venue's photo or title, I am sent to that venue's detail page.

## LISTING DETAILS
Given that I am a **logged in or logged out user**, I am able to view more details about a specific venue listing.

* **What routes should we use for Listing Details?**
We will use the route '/listings/<id>'.

* **What information will be displayed?**
There will be multiple photos of the venue, assuming that the host has uploaded more than one. There will be a Title, Price (per day), Description, Reviews, Amenities list, and a form to check availability.

* **What fields will be on the Check Availability form?**
Check in, check out, and number of guests.

### Acceptance Criteria
1. When I click on a listing on the Listings page, I am taken to a Listing Details page.
1. The Listing Details page displays multiple photos of the venue displayed in a carousel, assuming that the host has uploaded more than one. There will be a Title, Price (per day), Description, Reviews, Amenities list, and a form to check availability.
1. When I fill out the Check Availability form, I am given a message *on the same page* that informs me of whether or not the venue is available on those dates. 

## REVIEWS
### Questions
* **Will users have to have booked the venue in order to leave a review?**
Yes, users will have to have booked the venue.

* **Will hosts be able to review guests?**
- Discuss with rest of team

* **What information will be in a Review?**
A Review will consists of a star rating, a text field, and the user's username. 

* **How will a user leave a review?**
The 'Review' option only occurs after the event has happened. 

## BOOKINGS
### Questions
* **Will users be able to see venues that they have booked in the past?**
Yes, users will be able to see a list of venues they have booked in the past.

* **What routes will we use for Bookings?**
The routes will be /bookings/<user id> (to view all bookings) and /bookings/<user id>/<booking id> (to view the specific booking).

* **How will a user view a specific booking?**


### Acceptance Criteria

## MAP FEATURE
### Questions
### Acceptance Criteria

## USER PROFILES
### Questions
### Acceptance Criteria