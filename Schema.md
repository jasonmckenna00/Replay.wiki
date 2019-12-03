

## Users
| DataType| Column Name	|  Details 	|
|---	|---	|---	|
|   integer| id	|   not null, primary key	|
|   string| username|not null, unique, indexed  	|
|   string|   password_digest| not null, unique, indexed 	|
|   string|session_token   	| not null, unique, indexed  	|
|   datetime| created_at|not null|
|   datetime| updated_at   	|not null   	|

### 
- index on: `username, password_digest, session_token`
- unique:true `Id`, `username`, `password_digest`, `session_token` 


## Videos
| DataType| Column Name	|  Details 	|
|---	|---	|---	|
|   integer| ID	|  not null, primary key	|
|   integer	| user_id   	|not null, foreign key   	|
|   string	|title  |    	|not null, indexed
|   	text|   description	|not null   	|
|   string	|   url	|   not null, unique, indexed	|
|   datetime| created_at|not null|
|   datetime| updated_at   	|not null   	|

###
- `user_id` references `users`
- index on `title`,`url`
