# User API

## Login
- Endpoint : `/users/login`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
- Request Body :
```
{
	"username": "your_username",
	"password": "your_password"
}
```
- Response Body (Success) :
```
{
	"data": {
		"token": "jwt_token_here"
	}
}
```