# Navigation

* [Login](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#post)
* [AuthMe](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#get-me)

## POST /
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    email: string,
    password: string,
  }
} 
```
### Response body
```
{
   _id: string,
   username: string,
   email: string,
   createdat: string,
   updatedAt: string,
}
```
### Expected exceptions
```
400 {message: "Invalid email or password"}
500 {message: "Server error"}
```


***


## GET /me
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
   _id: string,
   username: string,
   email: string,
   createdat: string,
   updatedAt: string,
}
```
### Expected exceptions
```
404 {message: "Could not find user"}
500 {message: "Server error"}
```