# Navigation

* [Is password valid](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Password#post)

## POST /
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    password: string,
  }
} 
```
### Response body
```
{
  message: "Succes"
}
```
### Expected exceptions
```
400 {message: "Incorrect data"}
404 {message: "User not found"}
404 {message: "Invalid password"}
500 {message: "Internal server error"}
```