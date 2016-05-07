The schema utilizes the username of the account as the key to the values in the  JSON trees.

Firebase uses a JSON database, the branches are:
* Confirmed: holds a user’s confirmed relationships
* Pending: holds a user’s pending relationships
* Rejected: holds user’s dismissed, denied, or removed relationships
* roamingList: holds user’s to be matched under subtrees
* (location, sex, sexual or., and age range)
* Queue: stages potential user matches for viewing branch
* Viewing: holds the users that a user is currently viewing
* Users: holds user’s information, email, username, qualities, and contact information
* Roaming: holds the user’s desired match information
* Images: holds the profile picture of the user

Picture of schema:
https://docs.google.com/presentation/d/1jWcjeTMTrTRLbRvJJpxK4pRvQBu-VS1cbaQtUeOrSCE/edit#slide=id.g13db7902cb_0_36