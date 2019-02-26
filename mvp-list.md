# MVP List
SoundCrowd is a clone of SoundCloud built from scratch using rails and react-redux. It is a social media and music streaming application that allows users to upload their own music, play music uploaded by other users, and comment on songs. The project is styled to look like the original application and features smooth, bug-free navigation and seed data to demonstrate features.

### 1. Hosting on Heroku
### 2. User Auth
  * Users can sign up, log in, and log out.
  * Users can log in with a demo login without having to create an account.
  * Users won't be able to access many features unless they're logged in, and will have access to different pages/components based on whether they're logged in.
### 3. Production Readme
### 4. Song CRUD
  * Users can create, view(and listen to), update, and delete songs
  * A user can only upload songs to their own account, and cannot update or delete songs uploaded by another user
  * Users can listen to songs uploaded by all users, and will have access to songs from several different pages/components
### 5. Continuous Song Play
  * Once a user starts playing a song, a progress bar will appear at the bottom of the page displaying the time elapsed and time left in the song.
  * The progress bar will persist as the user navigates the site, and music will keep playing until the user presses pause/stop or manually refreshes their browser.
  * Once a song has finished, another (related or random) song will start playing
### 6. Comments
  * Users can view comments on a song by visiting that song's view page.
  * Users can create, read, update, and destroy comments on any song they choose.
  * When leaving a comment, the new comment will appear without needing to refresh the browser.
### 7. User Pages
  * Users can create/edit their screen name, full name, location, and profile picture. All of these are optional, and a default profile picture will be assigned if the user doesn't use one.
  * Users can create, edit, and delete an optional description and background photo that will appear on their page.
  * Users can "repost" songs, which will appear on their user page
  * **stretch goal** _Users can follow other users. Following and followed users will be displayed on the user page_