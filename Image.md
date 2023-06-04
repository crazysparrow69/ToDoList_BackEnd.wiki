# Navigation

* [GET](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Image#get-image)
* [POST](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Image#post-image)

## GET /image
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
```none```
### Response body
```
{
  _id: string,
  image: string,
  userId: string 
}
```
### Expected exceptions
```
404 {message: "Could not find an image"}
500 {message: "Server error"}
```


***


## POST /image
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
  image: string
} 
```
### Response body
```
{
   url: string
}
```
### Expected exceptions
```
409 {message: err.message}
```