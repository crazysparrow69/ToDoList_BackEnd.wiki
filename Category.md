# Navigation

* [Get category by id](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Category#get-categorycategoryid)
* [Get all categories](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Category#get-category)
* [Create category](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Category#post-category)
* [Update category](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Category#patch-categorycategoryid)
* [Delete category](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Category#delete-categorycategoryid)

## GET /category:categoryId
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
  params: {
    id: string,
  }
} 
```
### Response body
```
{
  _id: string,
  title: string,
  user: string,
  color: string
}
```
### Expected exceptions
```
400 {message: "Id required"}
404 {message: "Could not find category"}
500 {message: "Internal server error"}
```
***


## GET /category
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
  params: {
    title?: string,
    color?: string,
    page?: number,
    limit?: number
  }
} 
```
### Response body
```
{
  _id: string,
  title: string,
  user: string,
  color: string
}[]
```
### Expected exceptions
```
404 {message: "Categories page not found"}
500 {message: "Server error"}
```


***


## POST /category
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    title: string,
    color: string
  }
} 
```
### Response body
```
{
  _id: string,
  title: string,
  color: string,
}
```
### Expected exceptions
```
400 {message: "Incorrect data", errors: string[]}
400 {message: "Title already in use"}
500 {message: "Server error"}
```


***


## PATCH /category:categoryId
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 params: {
    id: string
  },

 body: {
    title?: string,
    color?: string,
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
400 {message: "Id required"}
400 {message: "Incorrect data", errors: string[]}
404 {message: "Could not find category"}
500 {message: "Internal server error"}
```


***


## DELETE /category:categoryId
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
400 {message: "Id required"}
404 {message: "Could not find category"}
500 {message: "Internal server error"}
```