# User API

## Login
- Endpoint : `/users/login`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
- Request Body :
```
{
	"username": "username9",
	"password": "your_password"
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
        	"id": "5f126fcb53a471233749cd85",
        	"username": "username9",
        	"email": "email9@gmail.com",
        	"roles": [
            		"ROLE_USER"
        	],
        	"tokenType": "Bearer",
        	"accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZTkiLCJpYXQiOjE1OTUwNDM4ODcsImV4cCI6MTU5NTEzMDI4N30.nrendSeE8sp643ZD_Nfk1G_ZxFk8Xgkk8a4YyEZ3eSk10CYN-g_XI5gni2jMAgRAeOTWps-cj9e3RfOE5VToA"
	}
}
```

## Register
- Endpoint : `/users/register`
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
	"errorMessage": null,
	"errorCode": null,
	"success": true
}
```

## Get All Users
- Endpoint : `/users`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"content": [{
		"id": "asfaslfaslfbasldas",
		"username": "your_username",
		"identity": "sadasdasasfas",
		"status": "Verified",
	}, {
		"id": "asfaslfaslfbasldas",
		"username": "your_username",
		"identity": "sadasdasasfas",
		"status": "Verified",
	}]
}
```

## Get User by Id
- Endpoint : `/users/{id}`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
		"id": "asfaslfaslfbasldas",
		"username": "your_username",
		"email": "your_email@gmail.com",
		"fullname": "Your Fullname",
		"phone": "1231241212",
		"status": "Verified",
		"avatar": "iashfoasfaisbfoabowfab"
	}
}
```

## Update User by Id
- Endpoint : `/users/{id}`
- HTTP Method : `PUT`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Request Body :
```
{
	"username": "your_username",
	"email": "your_email@gmail.com",
	"password": "your_password",
	"fullname": "Your Fullname",
	"phone": "1231241212",
	"status": "Verified",
	"avatar": "iashfoasfaisbfoabowfab",
	"identity": "safasfasfasgafa"
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
		"id": "asdasfafas",
		"username": "username8",
		"email": "email10@gmail.com",
		"fullname": null,
		"phone": "123456789",
		"status": "Unverified",
		"avatar": "iashfoasfaisbfoabowfab",
		"identity": "safasfasfasgafa"
	}
}
```

## Logout
- Endpoint : `/users/logout`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true
}
```

# Disaster API

## Get All Disaster
- Endpoint : `/disasters`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Request Parameter :
	- `display` : string
	- `userId` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"content": [{
		"id": "asfaslfaslfbasldas",
		"name": "Banjir Palu",
		"category": "Flood",
		"status": "Verified",
		"location": { 
			"name": "Kec. Palu",
			"map": {
				"type": "Point",
				"coordinates": [10.123, 214.12]
			}
		},
		"display": "Show",
		"createdAt": ISODate("2012-10-15T21:26:17Z"),
		"updatedAt": ISODate("2012-10-15T21:26:17Z"),
		"reporter": {
			"id": "asdasfasfqwafw2",
			"username": "your_username"
		}
	}, {
		"id": "asfaslfaslfbasldas",
		"name": "Banjir Palu",
		"category": "Flood",
		"status": "Verified",
		"location": { 
			"name": "Kec. Palu",
			"map": {
				"type": "Point",
				"coordinates": [10.123, 214.12]
			}
		},
		"display": "Show",
		"createdAt": ISODate("2012-10-15T21:26:17Z"),
		"updatedAt": ISODate("2012-10-15T21:26:17Z"),
		"reporter": {
			"id": "asdasfasfqwafw2",
			"username": "your_username"
		}
	}]
}
```

## Get Disaster by Id
- Endpoint : `/disasters/{id}`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
		"id": "asfaslfaslfbasldas",
		"name": "Banjir Palu",
		"category": "Flood",
		"description": "Any description here",
		"location": { 
			"name": "Kec. Palu",
			"map": {
				"type": "Point",
				"coordinates": [10.123, 214.12]
			}
		},
		"evidence": "any_domain_here",
		"updatedAt": ISODate("2012-10-15T21:26:17Z"),
	}
}
```

## Post a Disaster
- Endpoint : `/disasters`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Request Body :
```
{
	"name": "Banjir Palu",
	"category": "Flood",
	"description": "Any description here",
	"location": { 
		"name": "Kec. Palu",
		"map": {
			"type": "Point",
			"coordinates": [10.123, 214.12]
		}
	},
	"evidence": "any_domain_here",
	"reporter": "asdasfasfqwafw2"
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true
}
```

## Update a Disaster
- Endpoint : `/disasters/{id}`
- HTTP Method : `PUT`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Request Body :
```
{
	"name": "Banjir Palu",
	"category": "Flood",
	"description": "Any description here",
	"status": "Verified",
	"location": { 
		"name": "Kec. Palu",
		"map": {
			"type": "Point",
			"coordinates": [10.123, 214.12]
		}
	},
	"display": "Show",
	"evidence": "any_domain_here"
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
                "id": "5f194d5fb8ab3007d778b006",
                "name": "Banjir Palu 3",
                "category": "Flood",
                "status": "Pending",
                "description": "Any description here",
                "evidence": "any_domain_here1",
                "location": {
                        "name": "Kec. Palu1",
                        "map": {
                                "type": "Point",
                                "coordinates": [11.123, 211.12]
                        }
                },
                "display": "Hidden",
                "updatedAt": 1595493727489
        }
}
```

## Delete a Disaster
- Endpoint : `/disasters/{id}`
- HTTP Method : `DELETE`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true
}
```

# Fundraising API

## Get All Fundraising
- Endpoint : `/fundraisings`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Request Parameter :
	- `limit` : int
	- `status` : string
	- `userId` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"content": [{
		"id": "asfaslfaslfbasldas",
		"title": "Bantuan Banjir Palu",
		"image": "asfjasasdasdafasfjwoqjfa;",
		"day": 80,
		"target": 10000000.00,
		"status": "Ongoing",
		"endDate": ISODate("2012-10-15T21:26:17Z"),
		"createdAt": ISODate("2012-10-15T21:26:17Z"),
		"organizer": {
			"id": "asdasfasfqwafw2",
			"username": "your_username",
			"fullname": "Your Fullname"
		},
		"totalDonation": 5000000.00
	}, {
		"id": "asfaslfaslfbasldas",
		"title": "Bantuan Banjir Palu",
		"image": "asfjasafasdasdsasfjwoqjfa;",
		"day": 80,
		"target": 10000000.00,
		"status": "Ongoing",
		"endDate": ISODate("2012-10-15T21:26:17Z"),
		"createdAt": ISODate("2012-10-15T21:26:17Z"),
		"updatedAt": ISODate("2012-10-15T21:26:17Z"),
		"organizer": {
			"id": "asdasfasfqwafw2",
			"username": "your_username",
			"fullname": "Your Fullname"
		},
		"totalDonation": 5000000.00
	}]
}
```

## Get Fundraising by Id
- Endpoint : `/fundraisings/{id}`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
- Path Variable :
	- `id` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
		"id": "asfaslfaslfbasldas",
		"title": "Bantuan Banjir Palu",
		"description": "Any description here",
		"image": "asfjasasdasdafasfjwoqjfa;",
		"day": 100,
		"target": 10000000.00,
		"endDate": ISODate("2012-10-15T21:26:17Z"),
		"organizer": {
			"id": "1231r2141231",
			"fullname": "Your Fullname"
		},
		"updatedAt": ISODate("2012-10-15T21:26:17Z"),
		"banks": [{
			"bankId": 0,
			"name": "BNI",
			"accountNumber": "1241241241",
			"accountHolder": "Any Name Here"
		}, {
			"bankId": 1,
			"name": "BNI",
			"accountNumber": "1241241241",
			"accountHolder": "Any Name Here"
		}],
		"totalDonation": 5000000.00,
		"donationByBank": [{
			"bankId": 0,
			"total": 241241231.00
		}, {
			"bankId": 1,
			"total": 241241231.00
		}]
		"donaturs": 403
	}
}
```

## Post a Fundraising
- Endpoint : `/fundraisings`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Request Body :
```
{
	"title": "Bantuan Banjir Palu",
	"description": "Any description here",
	"image": "asfjasasdasdafasfjwoqjfa;",
	"day": 80,
	"target": 10000000.00,
	"banks": [{
		"bankId": 0,
		"name": "BNI",
		"accountNumber": "1241241241",
		"accountHolder": "Any Name Here"
	}, {
		"bankId": 1,
		"name": "BNI",
		"accountNumber": "1241241241",
		"accountHolder": "Any Name Here"
	}],
	"organizer": "asdfhasbfuoqowi"
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true
}
```

## Update a Fundraising
- Endpoint : `/fundraisings/{id}`
- HTTP Method : `PUT`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Request Body :
```
{
	"title": "Bantuan Banjir Palu",
	"description": "Any description here",
	"image": "asfjasasdasdafasfjwoqjfa;",
	"day": 80,
	"target": 10000000.00,
	"status": "Ongoing",
	"banks": [{
		"bankId": 0,
		"name": "BNI",
		"accountNumber": "1241241241",
		"accountHolder": "Any Name Here"
	}, {
		"bankId": 1,
		"name": "BNI",
		"accountNumber": "1241241241",
		"accountHolder": "Any Name Here"
	}]
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
		"title": "Bantuan Banjir Palu",
		"description": "Any description here",
		"image": "asfjasasdasdafasfjwoqjfa;",
		"day": 80,
		"target": 10000000.00,
		"status": "Ongoing",
                "startDate": 123124124123,
                "endDate": 123124124123,
		"banks": [{
			"bankId": 0,
			"name": "BNI",
			"accountNumber": "1241241241",
			"accountHolder": "Any Name Here"
		}, {
			"bankId": 1,
			"name": "BNI",
			"accountNumber": "1241241241",
			"accountHolder": "Any Name Here"
		}],
                "createdAt": 123124124123,
                "updatedAt": 123124124123
	}
}
```

## Delete a Fundraising
- Endpoint : `/fundraisings/{id}`
- HTTP Method : `DELETE`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true
}
```

# Donation API

## Get All Donation
- Endpoint : `/donations`
- HTTP Method : `GET`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Request Parameter : 
	- `userId` : string
	- `fundraisingId` : string
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"content": [{
		"id": "asfaslfaslfbasldas",
		"nominal": 10000.00,
		"proof": "asfjasasdasdafasfjwoqjfa;",
		"status": "Pending",
		"createdAt": ISODate("2012-10-15T21:26:17Z"),
		"donatur": {
			"id": "asdasfasfqwafw2",
			"username": "your_username",
		},
		"fundraising": {
			"title": "Bantuan Banjir Palu"
		}
	}, {
		"id": "asfaslfaslfbasldas",
		"nominal": 10000.00,
		"proof": "asfjasasdasdafasfjwoqjfa;",
		"status": "Pending",
		"createdAt": ISODate("2012-10-15T21:26:17Z"),
		"donatur": {
			"id": "asdasfasfqwafw2",
			"username": "your_username",
		},
		"fundraising": {
			"title": "Bantuan Banjir Palu"
		}
	}]
}
```

## Post a Donation
- Endpoint : `/donations`
- HTTP Method : `POST`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Request Body :
```
{
	"nominal": 10000.00,
	"proof": "asfjasasdasdafasfjwoqjfa;",
	"donatur": "asdasfasfqwafw2",
	"bank": 0,
	"fundraising": "asfaslfaslfbasldas"
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true
}
```

## Update a Donation
- Endpoint : `/donations/{id}`
- HTTP Method : `PUT`
- Request Header :
	- Accept : `application/json`
	- Authorization: `Bearer jwt_token_here`
- Path Variable :
	- `id` : string
- Request Body :
```
{
	"id": "asfaslfaslfbasldas"
	"status": "Pending"
}
```
- Response Body (Success) :
```
{
	"errorMessage": null,
	"errorCode": null,
	"success": true,
	"value": {
		"id": "asdasfafas",
		"status": "Unverified"
	}
}
```