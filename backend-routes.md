# Backend Routes

### HTML
  * `GET /` `StaticPagesController#root`
    
    SoundCrowd is a single-page application, so it will only render one HTML file which will be dynamically updated by the frontend.

### API Routes
#### `users`
  * `GET /api/users` - returns relevant users
  * `POST /api/users` - signs up a new user
  * `GET /api/users/:id` - returns data for a single user
  * `PATCH /api/users/:id` - edits a user's information
  * `DELETE /api/users/:id` - deletes a user's account

### `songs`
  * `GET /api/songs` - returns relevant songs
  * `POST /api/songs` - creates new song
  * `GET /api/songs/:id` - returns data for a single song
  * `PATCH /api/songs/:id` - edits/updates a song
  * `DELETE /api/songs/:id` - deletes a song
  
### `comments`
  * `GET /api/songs/:song_id/comments` - returns all the comments on a specified song
  * `POST /api/songs/:song_id/comments` - creates a new comment on a song
  * `DELETE /api/songs/:song_id/comments/:id` - deletes a comment
  * `PATCH /api/songs/:song_id/comments/:id` - edits/updates a comment
  * `GET /api/users/:user_id/comments` - returns data about a specified user's comments