## Authentication

*  A new user can sign up for an account. After successful registration, a session is established.
    * `POST /api/auth/signup`
* An existing user can log in to their account, establishing a session.
    * `POST /api/auth/login`
* A logged-in user can log out, ending the session.
    * `POST /api/auth/logout`

## Users

* A logged-in user can get a list of all users.
    * `GET /api/users`
* A logged-in user can view a user.
    * `GET /api/users/:id`
* A logged-in user can edit their profile.
    * `PUT /api/users/:id`

## Friends

* A logged-in user can create a new friendship.
  * `POST /api/friendships`
* A logged-in user can view a friendship that they're a part of.
  * `GET /api/friendships/:id`
* A logged-in user can get a list of all their active friendships.
  * `GET /api/friendships`
* A logged-in user can update their friendship's active status.
  * `PUT /api/friendships/:id`

## Expenses

* A logged-in user can create a new expense.
  * `POST /api/expenses`
* A logged-in user can view their balance summary.
  * `GET /api/expenses/summary`
* A logged-in user can get a list of all their created expenses.
  * `GET /api/expenses`
* A logged-in user can get a list of all their unsettled expenses.
  * `GET /api/expenses/unsettled`
* A logged-in user can get a list of all their settled expenses.
  * `GET /api/expenses/settled`
* A logged-in user can view an expense that they're a part of.
  * `GET /api/expenses/:id`
* A logged-in user can update their expense.
  * `PUT /api/expenses/:id`
* A logged-in user can delete their expense.
  * `DELETE /api/expenses/:id`

## Payments

* A logged-in user can create a new payment to an active friend that they owe.
  * `POST /api/payments`
* A logged-in user can get a list of all their sent payments.
  * `GET /api/payments/sent`
* A logged-in user can get a list of all their received payments.
  * `GET /api/payments/received`
* A logged-in user can delete their payment.
  * `DELETE /api/payments/:id`

## Comments

* A logged-in user can add a comment to an expense that they're a part of.
  * `POST /api/comments/:expense_id`
* A logged-in user can get a list of all comments for an expense that they're a part of.
  * `GET /api/comments/:expense_id`
* A logged-in user can update their comment.
  * `PUT /api/comments/:id`
* A logged-in user can delete their comment.
  * `DELETE /api/comments/:id`
