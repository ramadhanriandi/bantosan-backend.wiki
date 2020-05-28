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

## Register
- Endpoint : `/users`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
- Request Body :
```
{
	"username": "your_username",
	"email": "your_email",
	"password": "your_password"
}
```
- Response Body (Success) :
```
{
	"data": {
		"username": "your_username",
		"email": "your_email"
	}
}
```