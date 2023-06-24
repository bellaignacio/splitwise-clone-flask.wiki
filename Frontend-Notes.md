### About SplitSmart (as logged out user) `/`

**Top Header** =>
* SplitSmart logo and title (most left)
  * click redirects to About SplitSmart page
* Log in button and Sign up button (most right)
  * Log in - click redirects to Login page
  * Sign up - click redirects to Signup page

**Main Content** =>
* Dynamic "slideshow"
  * Less stress when sharing expenses with ... [on trips, with housemates, with your partner, with anyone].
* Track balances
  * Keep track of shared expenses, balances, and who owes who.
* Organize expenses
  * Split expenses with any group: trips, housemates, friends, and family.
* Add expenses easily
  * Quickly add expenses on the go before you forget who paid.
* Pay friends back
  * Settle up with a friend and record any cash or online payment.

### Login `/login`

**Top Header** =>
* SplitSmart logo and title (most left)
  * click redirects to About SplitSmart page
* Log in button and Sign up button (most right)
  * Log in - click redirects to Login page
  * Sign up - click redirects to Signup page

**Login Form** =>
* Email address
* Password
* Log in button - click redirects to Dashboard page
* Demo user button - click redirects to Dashboard page

### Signup `/signup`

**SplitSmart Logo** =>
* click redirects to About SplitSmart page

**Signup Form** =>
* Name
* Email address
* Phone number
* Password
* Sign me up! button - click redirects to Dashboard page

### On Every Page (as logged in user)

**Top Header** =>
* SplitSmart logo and title (most left)
  * click redirects to Dashboard page
* Profile button and collapsible dropdown menu (most right)
  * Hello, {name}!
  * Logout - click redirects to About SplitSmart page

**Left-Side Navigation Bar** =>
* Dashboard - click redirects to Dashboard page
* All Expenses - click redirects to All Expenses page
* Friends list
  * + add button - click opens Add Friend modal
  * each Friend icon and name - click redirects to individual Friend page

**Right-Side Summary Bar** =>
* on All Expenses page
  * Total Balance (what you are owed or owe in TOTAL, sum up all friendship bills)
* on Friend pages
  * Total Balance (what you are owed or owe by THIS FRIEND, look at friendship row)
  * Remove this friend button - click opens Delete Friend modal

**Main Content Header** =>
* Title (page title or friend name)
* Add an expense button - click opens Add Expense modal
* Settle up button - click opens Settle Up modal
 
### Dashboard `/dashboard`

**Main Content** =>
* Subheader
  * total balance (combine all bills where Friendship.user_id is self)
  * you owe (combine all positive bills where Friendship.user_id is self)
  * you are owed (combine all negative bills where Friendship.user_id is self)
* You Owe list (left, Friendships where user_id is self, bill amounts are > 0)
  * friend name - "you owe {Friendship.bill}"
  * click redirects to individual Friend page
* You Are Owed list (right, Friendships where user_id is self, bill amounts are < 0)
  * friend name - "owes you {Friendship.bill}"
  * click redirects to individual Friend page

### All Expenses `/all`

**Main Content** =>
* in chronological order (most recent on top)
* Expense headers - click expands Expense Details section
  * expenses user created with 1 person: {date} {receipt-img} {description} you paid: {amount} you lent {friend}: {amount - amount_due}
  * expenses user created with 2+ people: {date} {receipt-img} {description} you paid: {amount} you lent: {amount - amount_due} 
  * expenses user gets charged: {date} {receipt-img} {description} {friend} paid: {amount} {friend} lent you: {amount_due}
  * red X on hover - click opens Delete Expense modal
* Payment headers - click expands Payment Details section
  * user makes payment: {dollar-img} {name} paid {friend} {amount}
  * user receives payment: {dollar-img} {friend} paid {name} {amount}
  * red X on hover - click opens Delete Payment modal

### Expense Details section

**Subheader** =>

**Comments** =>

### Payment Details section

**Subheader** =>

### Friend `/friends/:id`
### Add Friend modal
### Delete Friend modal
### Add Expense modal
### Delete Expense modal
### Settle Up modal
### Delete Payment modal


