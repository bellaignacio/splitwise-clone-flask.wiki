https://docs.google.com/presentation/d/1fgfmkNSamW_tzlkA0a3JabgudIwUuboKwuFkQ3PXQ-M/edit?usp=sharing

Signing up creates a new row in users table

Adding a friend creates two new rows in friendships table (can only add friend with existing row in users table)
* Aurora (1) adds Dmytro (2) as a friend, user_id=1/friend_id=2 AND user_id=2/friend_id=1

Removing a friend sets the two rows in friendships table to is_active=False
* prevents history from being deleted, over complicated delete cascade

a POSITIVE BILL from user 1 to friend 2 = user 1 owes friend 2

a NEGATIVE BILL from user 1 to friend 2 = user 1 is owed from friend 2

Adding an expense creates a new row in expenses table
* creates a new row for each participant in expense_participants table, ref. friendship_id
* adds to and subtracts from two rows' bill amounts in friendships table

Updating an expense (description, amount) updates the row in expenses table
* updates amounts of rows in expense_participants table
* if is_settled was True, sets it back to False if amount_due increases
* adds to or subtracts from two rows' bill amounts in friendships table

Deleting an expense deletes the row in expenses table
* deletes the rows in expense_participants table
* deletes the rows in comments table
* adds to or subtracts from two rows' bill amounts in friendships table

Adding a comment creates a new row in comments table

Updating a comment updates the row in comments table

Deleting a comment deletes the row in comments table

Creating a bill happens automatically, when a friendship is created
* two rows in friendships table are created with bill defaulted to 0

Updating a bill happens automatically, when an expense is added, updated, or deleted
* two rows in friendships table are updated (one goes UP, other goes DOWN)

"Deleting" a bill happens when a user settles up (can only settle a bill that is POSITIVE, and in whole)
* two rows in friendships table are updated to 0
* Settling up creates a row in payments table (to keep history)
* Updates the rows in expense_participants table (is_settled)


