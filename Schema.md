

## Users
| DataType| Column Name	|  Details 	|
|---	|---	|---	|
|   Integer| ID	|   Not Null, Primary Key	|
|   String| Username|Not Null, Unique, Indexed  	|
|   String|   Password_digest| Not Null, Unique, Indexed 	|
|   String|Session_token   	| Not Null, Unique, Indexed  	|
|   Datetime| Created_at|Not Null|
|   	Datetime| Updated_at   	|Not Null   	|

### 
- Index on: `username, password_digest, session_token`
- `Id`, `username`, `password_digest`, `session_token` unique:true

