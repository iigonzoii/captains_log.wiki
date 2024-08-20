# User Stories

## Users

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
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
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
    * I can log out of my account and be redirected to a page displaying recent routes.
      * So that I can easily log out to keep my information secure.

## 1. Course

### Create courses

* As a logged in user, I want to be able to post new route.
  * When I'm on the `/new-course` page:
    * I can write and submit a new course.
      * So that I can keep track of my adventures, memories, and share travels with other adventure seekers.

### Viewing courses

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent courses.
  * When I'm on the `/courses` page:
    * I can view the four most recently posted courses.
      * So that I can look at the images, difficulty, resource availability, and descriptions of a course.

* As a logged in _or_ logged out user, I want to be able to view a specific course and the associated experiences of other users who have also explored that course.
  * When I'm on the `/courses/:id` page:
    * I can view the content of the course, as well as the associated experiences.
      * So that I can read and interact with the experience of others who have taken that course as well as add my own.

### Updating Courses

* As a logged in user, I want to be able to edit my course by clicking an Edit button associated with the course
  * When I'm on the `/courses`, `/courses/:id`, or `/users/:id/courses` pages:
    * I can click "Edit" to make permanent changes to courses I have posted.
      * So that I can update my experiences during and after my adventure.

### Deleting Courses

* As a logged in user, I want to be able to delete my courses by clicking a Delete button associated with the course.
  * When I'm on the `/courses`, `/courses/:id`, or `/users/:id/courses` pages:
    * I can click "Delete" to permanently delete a course I have posted.
      * So if I decide that I don't want to share the hidden gem I discovered, I can remove it.

## 2. Experiences 

### Create Experiences 

* As a logged in user, I want to be able to post new Experiences.
  * When I'm on the `/course/:id` page:
    * I should be able to click on the "post experience" button.
    * I can write and submit a new experience on someones course.
    * So that I can share my knowledge of that area and other hidden gems nearby.

### Viewing Experiences 

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent experiences tied to a course.
  * When I'm on the `/courses/:id` page:
    * I can view all the experiences other users have posted to this course.
      * So that I can learn about that area from the perspective of multiple people.

### Updating Experiences 

* As a logged in user, I want to be able to edit my experiences by clicking an Edit button associated with the Experience.
  * When I'm on the `/courses/:id` page:
    * I can click "Edit" to make permanent changes to experiences that I have posted.
      * So that I can add new things to another users route if I ride it more than once.

### Deleting Experiences

* As a logged in user, I want to be able to delete my experiences by clicking a Delete button associated with the course.
  * When I'm on the `/courses/:id` page:
    * I can click "Delete" to permanently delete an experience I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
