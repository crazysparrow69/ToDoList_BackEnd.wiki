# Navigation

* [Get user](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#get-user)
* [Get all users](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#get-user)
* [Create user](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#post-user)
* [Update user](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#patch-useruserid)
* [Delete user](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#delete-useruserid)

## GET /user/me
### Authorization
```Bearer <JWT AccessToken>```
### Response body
```
{
  _id: ObjectId,
  username: string,
  email: string,
  tasks: ObjectId{ref: Task}[],
  categories: ObjectId{ref: Category}[],
  avatar: ObjectId{ref: Avatar},
  createdAt: Date,
  updatedAt: Date
}
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```
***


## GET /user
### Authorization
```Bearer <JWT AccessToken>```
### Response body
```
{
  _id: ObjectId,
  username: string,
  avatar: ObjectId{ref: Avatar},
  createdat: string,
  updatedAt: string
}[]
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```


***


## POST /user/signup
### Request options
``` 
{
 body: {
    username: string,
    email: string,
    password: string
  }
} 
```
### Response body
```
{
  token: string
}
```
### Expected exceptions
```
400 {
  "message": "Email already in use",
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "email must be an email"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "password must be longer than or equal to 6 characters"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "password must be longer than or equal to 6 and shorter than or equal to 20 characters",
    "password must be a string"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```


***

## POST /user/signup
### Request options
``` 
{
 body: {
    username: string,
    email: string,
    password: string
  }
} 
```
### Response body
```
{
  token: string
}
```
### Expected exceptions
```
400 {
  "message": "Email already in use",
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "email must be an email"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "password must be longer than or equal to 6 characters"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "password must be longer than or equal to 6 and shorter than or equal to 20 characters",
    "password must be a string"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```


## PATCH /user:userId
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 params: {
    id: string
  },

 body: {
    email?: string,
    login?: string,
    password?: string,
  }
} 
```
### Response body
```
{
 message: "Success"
}
```
### Expected exceptions
```
400 {message: "Incorrect data", errors: string[]}
404 {message: "Could not find"}
500 {message: "Internal server error"}
```


***


## DELETE /user:userId
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 params: {
    id: string
  },
} 
```
### Response body
```
{
  message: "Success"
}
```
### Expected exceptions
```
404 {message: "Could not find"}
500 {message: "Internal server error"}
```
