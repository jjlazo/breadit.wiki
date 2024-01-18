# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` modal to allow me to visit the site as a guest without signing up.
  * When I'm on the `/login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Toasts.
      * So that I can easily log out to keep my information secure.

# User Stories

## Subbreadits

### Create Subbreadit
* As a logged in user, I want to be able to create a new Subbreadit.
    * When I'm on the `/subbreadits/new` page:
        * I can give my subbreadit a name and description.
        * As creator of the subbreadit I will be a moderator by default


### Viewing Subbreadits
* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent posts on the subbreadit


### Edit the details of a Subbreadit
* As a logged in user that is a moderator of a subbreadit I can:
    * Change the name of the subbreadit
    * Change the description of the subbreadit


### Delete a Subbreadit
* As a logged in user that is a moderator of a subbreadit I can:
    * Remove a Subbreadit and its associated posts/comments from the website


## Toasts

### Create Toasts

* As a logged in user, I want to be able to post new Toasts.
  * When I'm on the `/subbreadits/:subbreadit_id/toasts/new` page:
    * I can write and submit a new Toast.
      * So I can share all the pertinent bread info

### Viewing Toasts

* As a logged out user, I want to be able to view a selection of the most recent popular Toasts from all subbreadits.
  * When I'm on the `/` page:
    * I can view the ten most recently posted Toasts.
      * So that I can view the activity of the bread community.

* As a logged in user, I want to be able to be given a feed of Toasts from my subbreadits. 
  * When I'm on the `/` page:
    * I can view the ten most recently posted Toasts that I'm interested in.

* As a logged in _or_ logged out user, I want to be able to view a specific Toast and its associated comments.
  * When I'm on the `/toasts/:id` page:
    * I can view the content of the Toast, as well as the associated comments.


### Updating Toasts

* As a logged in user, I want to be able to edit my Toasts by clicking an Edit button associated with the Toast anywhere that Toast appears.
  * When I'm on the `/toasts`, `/toasts/:id`, or `/users/:id/toasts` pages:
    * I can click "Edit" to make permanent changes to Toasts I have posted.
      * So that I can fix any errors I make in my Toasts.

### Deleting Toasts

* As a logged in user, I want to be able to delete my Toasts by clicking a Delete button associated with the Toast anywhere that Toast appears.
  * When I'm on the `/toasts`, `/toasts/:id`, or `/users/:id/toasts` pages:
    * I can click "Delete" to permanently delete a Toast I have posted.
      * So that when I realize I made a bad Toast I can take it back.

## Comments

### Create Comments

* As a logged in user, I want to be able to post new Comments.
  * When I'm on the `/posts/:postid/new-comment` modal:
    * I can write and submit a new Comment.
      * So that I can share my thoughts and memes with my friends.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view Comments on posts.
  * When I'm on the `/posts/:postid` page:
    * I can view the associated Comments.
      * So that I can read and interact with the thoughts and memes of my friends.


### Updating Comments

* As a logged in user, I want to be able to edit my Comments by clicking an Edit button associated with the Comment anywhere that Comment appears.
  * When I'm on the `/posts/:postid` page:
    * I can click "Edit" to make permanent changes to Comments I have posted.
      * So that I can fix any errors I make in my Comments.
    * The comment will indicate that it has been updated with an (Edited) indicator next to the Edit button.

### Deleting Comments

* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comment anywhere that Comment appears.
  * When I'm on the `/posts/:postid` page:
    * I can click "Delete" to permanently delete a Comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Subscriptions

### Create Subscription

* As a logged in user, I want to be able to Subscribe to a Subreadit by clicking a Subscribe button associated with the Subreadit page I am on.
  * When I'm on the `/subreadit` page:
    * I can choose to subscribe to a specific subreadit and curate my feed.
      * So that I can share my thoughts and memes with my friends about a specific topic.

### Deleting Subscriptions

* As a logged in user, I want to be able to delete my Subscription by clicking an Unsubscribe button associated with the Subreadit anywhere that Subreadit appears.
  * When I'm on the `/subreadit` page:
    * I can click "Unsubscribe" to permanently unsubscribe from any subreadits I am subscribed to.
      * So that when I realize I am tired of seeing those kinds of posts, I can easily remove them from my curated feed.
