### `users`
- `GET /api/users/:user_id` - returns user profile with videos and 
subscribed channels

- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `videos`
- `GET /api/videos` - index
- `GET /api/videos/:video_id` - show
- `POST /api/videos` -create
- `PATCH /api/videos/:video_id` - edit
- `Delete /api/videos/:video_id` - destroy

### `comments`
- `GET /api/comments/:comments_id` - load comment into state
- `POST /api/videos/videoId/comments` - create
- `PATCH /api/videos/video_id/comments/:id` - edit
- `DELETE /api/videos/video_id/comments/:id` - delete comment

### `likes`
- `POST /api/videos/:video_id/likes` - like video
- `POST /api/videos/:video_id/:comment_id/likes` - like comment
- `DELETE /api/videos/:video_id/likes` - unlike video
- `DELETE /api/videos/:video_id/:comment_id/likes` - unlike comment