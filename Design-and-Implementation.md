# Observer Pattern
### Using Firebase API and Implementation Strategies
* States are automatically updated throughout the app based on any user changes to the database that affects the user's use of the application.

For instance a user is waiting for a response from a request, as soon as the requested user confirms them or rejects them, in the user's view it sends them both in the database and the app to the correct location.The users are moved to either the confirmed list or removed from all of their lists, this occurs consistently throughout the application.
         
 This also occurs for any of the User, Profile, or Image changes made by any user at any given time.

Observer Pattern:
All of the data changes pertaining to what the user is viewing are updated dynamically based on changes made by other users saved onto the database.

MVC Pattern:
Using Model/Util classes, Controllers in the form of Activities and Fragments and XML layouts, all of which allow the data in the database to be displayed and controlled. 
