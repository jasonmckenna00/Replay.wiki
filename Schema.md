

## Users
| DataType| Column Name	|  Details 	|
|---	|---	|---	|
|   integer| id	|   not null, primary key	|
| string| email| not null, unique, indexed|
|string| first_name| not null|
|string| last_name| not null
|   string|   password_digest| not null, indexed 	|
|   string|session_token   	| not null, unique, indexed  	|
| array| subscription_ids| not null, foreign_key|
|   datetime| created_at|not null|
|   datetime| updated_at   	|not null   	|

### 
- index on: `username, session_token`, 
- unique:true `Id`, `username`, `session_token`, `email`


## Videos
| DataType| Column Name	|  Details 	|
|---	|---	|---	|
|   integer| ID	|  not null, primary key	|
|   integer	| user_id   	|not null, foreign key   	|
|   string	|title  |    	|not null, indexed
|   	text|   description	|not null   	|
|   string	|  video_url	|   not null, unique, indexed	|
|   datetime| created_at|not null|
|   datetime| updated_at   	|not null   	|

###
- `user_id` references `users`
- index on `title`,`url`


## Comments
| DataType| Column Name	|  Details 	|
|---	|---	|---	|
|   integer| id	|  not null, primary key	|
|text| body| not null
|   integer	| user_id   	|not null, foreign key, indexed   	|
|   integer	| video_id  	|   not null, foreign key, indexed 	|
| integer| parent_comment_id| indexed|
| array| child_comment_ids| not null|
|   datetime| created_at|not null|
|   datetime| updated_at   	|not null   	|

###
- `users_id` references `users`
- `video_id` references `videos`

## Likes
| DataType 	| Column Name 	| Details               	|
|----------	|-------------	|-----------------------	|
| integer  	| id          	| not null, primary key, unique 	|
| boolean| dislike| not null|
|integer        |   user_id  |  not null, foreign key, indexed    	|
| datetime 	| created_at  	| not null              	|
| datetime 	| updated_at  	| not null              	|
### `ADAM` can video_id be null? if a like is on a comment, then we can deduce what video it's on

###
- `users_id` references `users`
- `video_id` references `videos`
- `comment_id` references `comments`
- index on `user_id`, `video_id`, `comment_id`


## Subscriptions
| DataType 	| Column Name 	| Details               	|
|----------	|-------------	|-----------------------	|
| integer  	| id          	| not null, primary key 	|
|     integer   	|   user_id          	|  not null, foreign_key, indexed     |
| array | channel_id | not null, foreign_key, indexed|
| datetime 	| created_at  	| not null   	|
| datetime 	| updated_at  	| not null       	|

###
- `users_id` references `users`
- will act as a joins table to connect users to their followed channels

