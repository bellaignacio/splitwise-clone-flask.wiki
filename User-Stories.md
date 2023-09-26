## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a signup form
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, email address, and preferred password on a clearly laid out form
    * I would like the website to log me in upon successful completion of the signup form
  * When I enter invalid data on the signup form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my entries

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a login form
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form
    * I would like the website to log me in upon successful completion of the login form
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Edit Profile

* As a logged in user, I want to edit my account information via a form.
* When I'm on the `/settings` page:
  * I can enter a new name on a clearly laid out form.
  * I can upload a new image to set as my profile picture on the same form.
* When I enter invalid data on the form:
  * I want the website to inform me of the validations I failed to pass.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user

### Log Out

* As a logged in user, I want to log out via an easy to find log out button inside the profile button's dropdown menu
  * When I'm on any page:
    * I can log out of my account and be redirected to the About Page for SplitSmart

## Friends

### Creating Friends

* As a logged in user, I want to be able to add new friends via an easy to find button inside the Navigation Bar
  * When I'm on any page (excluding the `/signup` or `/login` pages):
    * I can click "Add a friend" to view an Add Friend modal with a clearly laid out form
    * I can enter an email address of an existing account and an optional message
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Viewing Friends

* As a logged in user, I want to be able to view a list of my friends via the Navigation Bar
  * When I'm on any page (excluding the `/signup` or `/login` pages):
    * I can view a list of all my friends and click on any friend to redirect to their Friend Page

* As a logged in user, I want to be able to view an individual Friend Page
  * When I'm on the `/friends/:id` page:
    * I can view a list of all unsettled expenses for that friend

### Deleting Friends

* As a logged in user, I want to be able to remove my friend by clicking a button that appears on their Friend Page
  * When I'm on the `/friends/:id` page:
    * I can click "Remove this friend" to redirect me to the Edit Friend page

* As a logged in user, I want to be able to remove my friend on the Edit Friend page
  * When I'm on the `/friends/:id/edit` page:
    * I can click "Delete this friend" to make the friendship inactive

## Expenses

### Creating Expenses

* As a logged in user, I want to be able to add new expenses
  * When I'm on the `/dashboard`, `/all`, or `/friends/:id` pages:
    * I can click "Add an expense" to view an Add Expense modal with a clearly laid out form
    * I can enter the name(s) of existing friends, a description, and amount
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Viewing Expenses

* As a logged in user, I want to be able to view all of my expenses (settled and unsettled) and payments
  * When I'm on the `/all` page:
    * I can view the ten most recently posted expenses and payments

* As a logged in user, I want to be able to view specific expenses for a friend on their Friend Page
  * When I'm on the `/friends/:id` page:
    * I can click on a unsettled expense to view additional information and comments
    * I can click on "Show settled expenses" to view additional expenses

### Updating Expenses

* As a logged in user, I want to be able to update the description and/or amount of an expense
  * When I'm on the `/all`, or `/friends/:id` pages:
    * I can click on a unsettled expense to click on "Edit expense", and view an Edit Expense modal with a clearly laid out form
    * I can change the description and/or amount
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and reset the form to the original data

### Deleting Expenses

* As a logged in user, I want to be able to delete an expense by clicking a button that appears on each expense listing
  * When I'm on the `/all`, or `/friends/:id` pages:
    * I can click the red X button to permanently delete an expense

## Bills

### Creating Bills

* As a logged in user, I want to be able to create a bill
  * A bill gets created whenever I add a new friend

### Viewing Bills

* As a logged in user, I want to be able to see all of my bills
  * When I'm on the `/dashboard` page:
    * I can view all my positive bills under "You Owe"
    * I can view all my negative bills under "You Are Owed"

### Updating Bills

* As a logged in user, I want to be able to edit a bill
  * A bill gets updated whenever I charge or get charged an expense, or when an expense gets updated

* As a logged in user, I want to be able to "delete" a bill
  * A bill of positive value gets deleted when it is settled up in its entirety (no partial payments)
  * When I'm on any page (excluding the `/signup` or `/login` pages):
    * I can click "Settle up" to view a Settle Up modal with a clearly laid out form
    * I can enter the name of a friend which I have a positive bill amount for (auto-populates when clicking "Settle up" from a Friend Page)
    * The payment amount auto-populates to the entire bill amount
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

## Comments

### Creating Comments

* As a logged in user, I want to be able to add comments to an expense
  * When I'm on the `/all`, or `/friends/:id` pages:
    * I can click on an expense to enter my comment and click "Post"
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Viewing Comments

* As a logged in user, I want to be able to view comments of an expense
  * When I'm on the `/all`, or `/friends/:id` pages:
    * I can click on an expense to view all of its comments

### Updating Comments

* As a logged in user, I want to be able to edit my comments of an expense
  * When I'm on the `/all`, or `/friends/:id` pages:
    * I can click on an expense to view all of its comments and click the gray pencil button to open an Edit Comment modal with a clearly laid out form
    * I can change the comment
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and reset the form to the original data

### Deleting Comments

* As a logged in user, I want to be able to delete my comments of an expense
  * When I'm on the `/all`, or `/friends/:id` pages:
    * I can click on an expense to view all of its comments and click the red X button to permanently delete a comment
