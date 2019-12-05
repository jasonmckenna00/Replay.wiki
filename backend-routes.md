### `users`
- `GET /api/users` - returns user profile with videos and 
subscribed channels

- `GET /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `videos`
- `GET /api/videos` - index
- `GET /api/videos/:id` - show
- `POST /api/videos` -create
- `PATCH /api/videos/:id` - edit
- `Delete /api/videos/:id` - destroy

### `comments`
- `POST /api/videos/video_id/comments` - create
- `PATCH /api/videos/video_id/comments/:id` - edit
- `DELETE /api/videos/video_id/comments/:id` - delete comment

### `likes`
- `POST /api/videos/video_id/likes` - like video
- `POST /api/videos/video_id/comment_id/likes` - like comment
- `DELETE /api/videos/video_id/likes` - unlike video
- `DELETE /api/videos/video_id/comment_id/likes` - unlike comment