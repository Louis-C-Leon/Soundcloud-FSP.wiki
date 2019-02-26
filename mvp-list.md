# MVP List
### 1. Hosting on Heroku
### 2. User Auth
  1. Users can sign up, log in, and log out.
  2. Users can log in with a demo login without having to create an account.
  3. Users won't be able to access many features unless they're logged in, and will have access to different pages/components based on whether they're logged in.
### 3. Production Readme
### 4. Song CRUD
  1. Users can create, view(and listen to), update, and delete songs
  2. A user can only upload songs to their own account, and cannot update or delete songs uploaded by another user
  3. Users can listen to songs uploaded by all users, and will have access to songs from several different pages/components
### 5. Continuous Song Play
  1. Once a user starts playing a song, a progress bar will appear at the bottom of the page displaying the time elapsed and time left in the song.
  2. The progress bar will persist as the user navigates the site, and music will keep playing until the user presses pause/stop or manually refreshes their browser.
  3. Once a song has finished, another (related or random) song will start playing
### 6. Comments
  1. Users can view comments on a song by visiting that song's view page.
  2. Users can create, read, update, and destroy comments on any song they choose.
  3. When leaving a comment, the new comment will appear without needing to refresh the browser.
### 7. User Pages
  1. Users can create/edit their screen name, full name, location, and profile picture. All of these are optional, and a default profile picture will be assigned if the user doesn't use one.
  2. Users can create, edit, and delete an optional description and background photo that will appear on their page.
  3. Users can "repost" songs, which will appear on their user page
  4. **stretch goal** __Users can follow other users. Following and followed users will be displayed on the user page__