# Navigation

* [Get task by id](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Task#get-tasktaskid)
* [Get all tasks](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Task#get-task)
* [Create task](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Task#post-task)
* [Update task](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Task#patch-tasktaskid)
* [Delete task](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/Task#delete-tasktaskid)

## GET /task:taskId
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
  description: string,
  categories: string[],
  isCompleted: boolean,
  deadline: date,
  dateOfComplition: date,
  user: string,
  createdAt: string,
  updatedAt: string
}
```
### Expected exceptions
```
400 {message: "Id required"}
404 {message: "Could not find task"}
500 {message: "Internal server error"}
```
***


## GET /task
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
  params: {
    title?: string,
    description?: string,
    categories?: string,
    isCompleted?: boolean,
    deadline?: date,
    createdAt?: string,
    updatedAt?: string,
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
  description: string,
  categories: string[],
  isCompleted: boolean,
  deadline: date,
  dateOfComplition: date,
  user: string,
  createdAt: string,
  updatedAt: string
}[]
```
### Expected exceptions
```
404 {message: "Tasks page not found"}
500 {message: "Internal server error"}
```


***


## POST /task
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    title: string,
    description: string,
    categories?: string,
    user: string,
    deadline?: date,
    isCompleted?: boolean
  }
} 
```
### Response body
```
{
  _id: string,
  title: string,
  description: string,
  categories: string[],
  isCompleted: boolean,
  deadline: date,
  dateOfComplition: date,
  user: string,
  createdAt: string,
  updatedAt: string
}
```
### Expected exceptions
```
400 {message: "Incorrect data", errors: string[]}
500 {message: "Internal server error"}
```


***


## PATCH /task:taskId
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
  description?: string,
  categories?: string[],
  deadline?: date,
  isCompleted?: boolean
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
404 {message: "Could not find task"}
500 {message: "Internal server error"}
```


***


## DELETE /task:taskId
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
404 {message: "Could not find task"}
500 {message: "Internal server error"}
```

## GET /task/stats
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
```none```
### Response body
{
  date: date,
  counter: number
}[10]