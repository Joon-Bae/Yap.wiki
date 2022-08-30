# Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.
      * So that I can easily log out to keep my information secure.

<br></br>
# Business

### Post Business

* As a logged in user, I want to be able to post my business.
  * When I'm on the `/businesses/new` page:
    * I can post my business and provide the necessary details.
      * So that I can market my business.

### View Business
* As a logged in user, I want to be able to view all the businesses that I have posted.
  * When I'm on the `/users/:id/businesses` page:
    * I can view all of my business in one location.
      * So that I can keep track of my businesses.

* As a logged in user, I want to be able to view a specific business and its details .
  * When I'm on the `/businesses/:id` page:
    * I can view the details of that particular business.
      * So that I can make changes when necessary.

### Update Business

* As the owner of the business, I want to be able to edit the details of my business using an Edit button associated with the business.
  * When I'm on the `/businesses/:id` page:
    * I can click "Edit" to edit my business information.
      
### Delete Business

* As a logged in user, I want to be able to delete my business by clicking a Delete button associated with the business.
  * When I'm on the `/businesses/:id` pages:
    * I can click "Delete" to permanently delete a business and all of its associated reviews.

<br></br>
# Reviews

### Post Review

* As a logged in user, I want to be able to post a review for a business.
  * When I'm on the `/businesses/:id` page:
    * I can post my comment and provide the necessary details.
      * So that I can leave a review of my experience.

### View Reviews
* As a logged in user, I want to be able to view all the reviews that I posted.
  * When I'm on the `/users/:id/reviews` page:
    * I can view all of the reviews that I have made.
      * So that I can keep track of the my reviews.

* As a logged in user, I want to be able to view all of the reviews on a business .
  * When I'm on the `/businesses/:id` page:
    * I can view the reviews of that particular business.
      * So that I can see what others are saying about the business.

### Update Review

* As the creator of the review, I want to be able to edit the details of my review using an Edit button at the top of the page for the business.
  * When I'm on the `/businesses/:id` page:
    * I can click "Edit" to edit my review.
      
### Delete Review

* As a logged in user, I want to be able to delete my review by clicking a Delete button associated with the review.
  * When I'm on the `/businesses/:id` pages:
    * I can click "Delete" to permanently delete a review.