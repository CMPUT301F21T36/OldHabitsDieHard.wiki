## Project Part 2

### Paige Lekach
* Contributed in the brainstorming of the UI design and app functionality
* Contributed to the Product Backlog cards and creation of issues
* Contributed to the creation of the GitHub wiki
* Took down meeting minute notes

### Claire Martin
* Contributed in the brainstorming of the UI design and app functionality
* Contributed to the Product Backlog cards and creation of issues
* Contributed to the creation of the GitHub wiki
* Added minimum requirement of 2 reviews on PR's for repo security

### Gurbani Baweja
* Contributed in the brainstorming of the UI design and app functionality
* Refined brainstorming ideas before creating final storyboarding layout
* Contributed to the creation of the storyboarding and UI design of app

### Chanpreet Singh
* Contributed in the brainstorming of the UI design and app functionality
* Refined brainstorming ideas before creating final storyboarding layout
* Contributed to the creation of the storyboarding and UI design of app

### Filippo Ciandy
* Contributed in the brainstorming of the UI design and app functionality
* Contributed to the creation of CRC cards

### Rowan Tilroe
* Contributed in the brainstorming of the UI design and app functionality
* Contributed to the creation of CRC cards


## Project Part 3

### Paige Lekach
* Designed cohesive styling and UI for the app
* Re-did all styling for all activities to create dynamic styling
* Created TodayActivity, ProfileActivity, FollowingActivity
* Implemented Navigation bar
* Generated icons for navigation buttons
* Created intent tests for Login, ProfileActivity, FollowingActivity, TodayActivity
* Updated storyboard with implemented UI
* Updated documentation and github wiki
* Approved pull requests of other members
* Updated product backlog

### Claire Martin
* Habit class creation/updates and unit testing
* Updated documentation/comments and github wiki
* Created issues and stories as the requirements changed
* Organized product backlog
* Created HabitAdapter and TodayAdapter classes
* Created HabitListActivity class
* Added HabitEvent list to Habit class
* Completed habitevent fragment to include add functionality and add button
* Improved design and usability of habit and habitevent fragments
* Went through initial habit fragment code and fixed bugs that were not solved, refactored code to make sense with our design, added firestore connectivity so habits are actually added and deleted and made sure the fragment actually worked
* Went through initial habitevent fragment code and fixed bugs that were not solved, refactored code to make sense with our design, added firestore connectivity so habits events are actually added and deleted and made sure the fragment actually worked
* Approved pull requests of other members
* Improved OO design so that when a habit is deleted all of its habit events are also deleted

### Gurbani Baweja
* Started the habitevent fragment
* Implemented the view option for the habitevent fragment based on the milestone for Part3, faced a bug with the date API which was fixed by Claire and additional functionalities were implemented by Claire.  

### Chanpreet Singh
* Started the habit fragment
* Implemented habit add, edit, view and delete on habit fragment, however, another team member made changes as they saw fit.

### Filippo Ciandy
* Worked on UML
* Created HabitEventAdapter Class
* Created HabitEvent Class and unit tests
* Created HabitListActivity class
* Intent testing for HabitListActivity and HabitEventActivity
* Approved pull requests of other members
* Error checking our UI and app design

### Rowan Tilroe
* Worked on UML
* Firestore setup
* Firestore connectivity
* Create function to delete user from Firestore
* Created User class and unit tests
* Created Login activity
* Bug fixes for app integration
* Approved pull requests of other members

## Project Part 4
### Each group member was asked to fill in the tasks they completed below:

### Paige Lekach
* Created the CreateAccount activity separate from login page
* Updated the login page
* Created a UI plan for the profile activity
* Created a UI plan for the search activity
* Implemented the profile page
* Implemented the search page
* Implemented the UI functionality of following, followers, and followerRequests
* implemented the display of list of followers and who user is following
* Made the users clickable to display public data
* Implemented the search bar to search users in firestore database
* Implemented search result UI to display info if the user exists
* Generated a logo for the app on the login page
* Approved GitHub pull requests and submitted my own pull requests
* Updated backlog stories and issues
* Updated GitHub wiki

### Claire Martin
* Completed HabitEventFragment to have edit and delete functionality
* Implemented functionality to add a photo to a HabitEvent either by uploading or taking it with the camera
* Implemented functionality to add a location to a HabitEvent using Google Maps
* Implemented location permissions so that the app can ask the user for permission
* Used firebase storage to store images, using references to get them in the user database
* Created MyMapView class to adapt MapView for use within scrolling fragment interface
* Completed extensive javadoc comments and documentation, as well as updating the code to be in line with Java guidelines
* Created FollowingHabitFragment to display the details of a habit when a user clicks on the habit list of another user that they follow
* Updated HabitEvent class to have basic data types in order to work with Firestore and to use image references instead of images themselves
* Added/updated functions to HabitEvent class to get images, locations, and whether the location is saved or not
* Fixed bugs in code when needed
* Approved pull requests of other group members
* Organized Github issues and project backlog

### Gurbani Baweja
* Created intent tests for the final app. The four test classes that were updated are - HabitListActivityTest, HabitEventListActivityTest, ProfileActivityTest and TodayActivityTest. The five new test classes created were - CreateAccountTest, EditProfileActivityTest, FollowerActivityTest, FollowingActivityTest and LoginActivityTest. A total of 27 test cases were generated for the intent testing of the entire app. 
* Wrote additional Junit tests for the HabitEventTest for the updated image and location functionality.   
* Error checking + bug finding

### Chanpreet Singh
* Added input rules for habit title add and edit fragments. Added rules on the login page to ensure that username is min 4 character long and password is 8 characters long, with an upper, lower, digit and character. In habit event, the comment was made mandatory. 
* Implemented google sign-in/log out option, however, due to time constraints, other members were not able to incorporate the change due to other key pending requirement priorities, thus the google sign-in add-on was not merged and thus not reflected in the final app. 
* updated storyboard. 

### Filippo Ciandy
* Implemented drag and drop reorder habit list.
* Implemented habit progress indicator (backend).
* Changed habit adapter to recycler list.
* Created test for followscore method. 
* Approved pull requests
* Error checking + bug finding

### Rowan Tilroe
* Implemented FollowRequest Class
* Implemented FollowRequests API
* Implemented FollowRequestAdapter, containing buttons that invoke follow request handling
* Updated User class to support followers, following, and follow requests
* Updated User & Habit test cases
* Added indicator functionality for habit adaptors based on how well they are followed
* Adaptor refactoring
* Updated UML
* Pull request approval + bug finding