# Authentication
*  A new user can sign up for an account. After successful registration, a session is established.
    * `POST /api/auth/signup`
* An existing user can log in to their account, establishing a session.
    * `POST /api/auth/login`
* A logged-in user can log out, ending the session.
    * `POST /api/auth/logout`

# Users
* A logged-in user can view all users.
    * `GET /api/users`
* A logged-in user can view a user.
    * `GET /api/users/:id`

# Friends
* A logged-in user can create a new friendship.
  * `POST /api/friendships`
* A logged-in user can view a friendship.
  * `GET /api/friendships/:id`
* A logged-in user can get a list of all their friendships.
  * `GET /api/friendships`
* A logged-in user can update a friendship status.
  * `PUT /api/friendships/:id`


# Expenses
* A logged-in user can create a new expense.
  * `POST /api/expenses`
* A logged-in user can get a list of all their created expenses.
  * `GET /api/expenses`
* A logged-in user can get a list of all their unsettled expenses.
  * `GET /api/expenses/unsettled`
* A logged-in user can get a list of all their settled expenses.
  * `GET /api/expenses/settled`
* A logged-in user can get an expense's details.
  * `GET /api/expenses/:id`
* A logged-in user can update an expense.
  * `PUT /api/expenses/:id`
* A logged-in user can delete an expense.
  * `DELETE /api/expenses/:id`

# Payments
* A logged-in user can create a new payment.
  * `POST /api/payments`
* A logged-in user can get a list of all their sent payments.
  * `GET /api/payments/sent`
* A logged-in user can get a list of all their received payments.
  * `GET /api/payments/received`
* A logged-in user can delete a payment.
  * `DELETE /api/payments/:id`

# Comments
* A logged-in user can add a comment to an expense.
  * `POST /api/comments/:expense_id`
* A logged-in user can get a list of all comments for an expense.
  * `GET /api/comments/:expense_id`
* A logged-in user can update a comment.
  * `PUT /api/comments/:id`
* A logged-in user can delete a comment.
  * `DELETE /api/comments/:id`
