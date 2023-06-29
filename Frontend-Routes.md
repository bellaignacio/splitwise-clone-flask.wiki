### About SplitSmart (as logged out user) `/`

**Top Navigation Bar** =>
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

**Top Navigation Bar** =>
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
* First Name
* Last name
* Email address
* Phone number
* Image URL
* Password
* Sign me up! button - click redirects to Dashboard page

### On Every Page (as logged in user)

**Top Navigation Bar** =>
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
  * Total Balance (what you are owed or owe in TOTAL)
* on Friend pages
  * Total Balance (what you are owed or owe by THIS FRIEND)
  * Remove this friend button - click redirects to Edit Friend page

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
* in chronological order (most recent on the top)
* Expense headers - click expands Expense Details section
  * expenses user created with 1 person: {date} {receipt-img} {description} you paid: {amount} you lent {friend}: {amount - amount_due}
  * expenses user created with 2+ people: {date} {receipt-img} {description} you paid: {amount} you lent: {amount - amount_due} 
  * expenses user gets charged: {date} {receipt-img} {description} {friend} paid: {amount} {friend} lent you: {amount_due}
  * red X on hover - click opens Delete Expense alert
* Payment headers - click expands Payment Details section
  * user makes payment: {dollar-img} {name} paid {friend} {amount}
  * user receives payment: {dollar-img} {friend} paid {name} {amount}
  * red X on hover - click opens Delete Payment alert

### Expense Details section

**Subheader** =>
* Large receipt-img
* {description} 
* {amount} 
* Added by {creator} on {created_at}
  * if updated_at does not equal created_at: Last updated by {creator} on {updated_at}
* Edit expense button - click opens Edit Expense modal

**Main Content** =>
* Participant information (left)
  * {creator} paid {amount} and owes {amount_due}
  * for each participant: {friend} owes {amount_due}
* Comments + Comment Form (right)
  * listed chronologically (most recent on the bottom)
  * {name} {month day} {comment}
  * red X - click opens Delete Comment alert
  * pencil icon ?? - click opens Edit Comment modal
  * text area field to input new comment
  * Post button

### Payment Details section

**Subheader** =>
* Large dollar-img
* Payment
* {amount}
* Added by {creator} on {created_at}

**Main Content** =>
* Participant information (left)
  * {user} paid {amount}
  * {user} received {amount}

### Friend `/friends/:id`

**Main Content** =>
* in chronological order (most recent on the top)
* Expense headers - click expands Expense Details section
  * expenses user created: {date} {receipt-img} {description} you paid: {amount} you lent {friend}: {amount_due}
  * expenses user gets charged: {date} {receipt-img} {description} {friend} paid: {amount} {friend} lent you: {amount_due}
  * red X on hover - click opens Delete Expense alert
* Payment headers - click expands Payment Details section
  * user makes payment: {dollar-img} {name} paid {friend} {amount}
  * user receives payment: {dollar-img} {friend} paid {name} {amount}
  * red X on hover - click opens Delete Payment alert

### Edit Friend `/friends/:id/edit`

**Header** =>
* Edit friend info
* Email address of friend

**Edit Friend Form** =>
* If there are unsettled expenses: Some of your expenses with this person also involve other third parties. As a result, deleting this friend will not delete those expenses, and they will still be visible from the "All expenses" screen. However, this friend should be removed from your list of friends successfully.
* Cancel button - click redirects to Friend page
* Delete this friend button

### Add Friend modal

**Header** =>
* SplitSmart logo
* Invite friends

**Add Friend Form** =>
* Email address
* Message (optional)
* Send invites and add friends button
* red X on hover - click closes modal

### Add Expense modal

**Header** =>
* Add an expense

**Add Expense Form** =>
* With you and: {friends selection}
* Large receipt-img
* Description
* Amount
* Paid by you and split equally. ({amount_due}/person)
* Cancel button - click closes modal
* Save button - click closes modal

### Edit Expense modal

**Header** =>
* Edit expense

**Edit Expense Form** =>
* With you and: {friends selection} - prefilled
* Large receipt-img
* Description - prefilled
* Amount - prefilled
* Paid by you and split equally. ({amount_due}/person) - prefilled
* Cancel button - click closes modal
* Save button - click closes modal

### Settle Up modal

**Header** =>
* Settle up

**Add Payment Form** =>
* you paid {friend}
  * prefilled if on Friend page
* Amount
  * amount prefilled if positive bill
  * amount disabled if negative bill
* Cancel button - click closes modal
* Save button - click closes modal

### Edit Comment modal (?? how to make this not a modal)

**Header** =>
* Edit comment

**Edit Comment Form** =>
* Comment - prefilled
* Cancel button - click closes modal
* Save button - click closes modal

### Delete Expense alert

**Header** =>
* {url} says

**Delete Expense Form** =>
* Are you sure you want to delete this expense? This will completely remove this expense for ALL people involved, not just you.
* Cancel button - click closes alert
* OK button - click closes alert

### Delete Payment alert

**Header** =>
* {url} says

**Delete Payment Form** =>
* Are you sure you want to delete this payment?
* Cancel button - click closes alert
* OK button - click closes alert

### Delete Comment alert

**Header** =>
* {url} says

**Delete Comment Form** =>
* Are you sure you want to delete this comment?
* Cancel button - click closes alert
* OK button - click closes alert


