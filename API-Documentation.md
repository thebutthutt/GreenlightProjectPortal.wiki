# Greenlight Project Portal
* [HTTP Verbs](#http-verbs)
* [Error handling](#error-handling)
* [Request & Response Examples](#all-endpoints-and-request/reponse-examples)
    * [Projects](#projects)
    * [Proposals](#proposals)
    * [Archive](#archive)
    * [All-Items](#allitems)
    * [Login](#login)
    * [Project-View](#project-view)
    * [Create](#create)
    * [Edit](#edit)
## HTTP Verbs

The idea behind RESTful APIs is that it follows some sort of formatting structure that is consistent throughout this and other APIs. below is an example of how one my structure the urls and kinds of requests. 

| HTTP METHOD | POST            | GET       | PUT         | DELETE |
| ----------- | --------------- | --------- | ----------- | ------ |
| CRUD OP     | CREATE          | READ      | UPDATE      | DELETE |
| /dogs       | Create new dogs | List dogs | Bulk update | Delete all dogs |
| /dogs/1234  | Error           | Show Bo   | If exists, update Bo; If not, error | Delete Bo |

(Example from Web API Design, by Brian Mulloy, Apigee.)


## Errors

There are generally three common response codes indicating (1) success, (2) failure due to client-side problem, (3) failure due to server-side problem:
* 200s - OK
* 400s - Bad Request
* 500s - Internal Server Error

## Endpoints and Request/Reponse Examples

### /projects
Base endpoint: <Insert Endpoint Here> 

#### GET Request
Response body:

    {
        "projects": [
            {
                "_id": "5e8695b0cb2a6e3de83a7321",
                "ownerEUID": "jm4839",
                "ownerName": "Jacob Murillo",
                "contributers": [
                {
                   "contributerEUID": "hf3849", 
                   "contributerName": "Hanna Flores", 
                },
                ],
                "Status": "New",
                "description": "this project good", 
            },
        ], 
    }    

### /proposals
Base endpoint: <Insert Endpoint Here> 

#### GET Request 
Response body:
    
    {
        "proposals": [
            {
                "_id": "5e8695b0cb2a6e3de83a7321",
                "ownerEUID": "jm4839",
                "ownerName": "Jacob Murillo",
                "contributers": [
                {
                   "contributerEUID": "hf3849", 
                   "contributerName": "Hanna Flores", 
                },
                ],
                "Status": "Proposal",
                "description": "this project good",           
            },       
        ],    
    }    
### /archive
Base endpoint: <Insert Endpoint Here> 

### GET Request
Response body:

    {
        "archive": [
            {
                "_id": "5e8695b0cb2a6e3de83a7321",
                "ownerEUID": "jm4839",
                "ownerName": "Jacob Murillo",
                "contributers": [
                {
                   "contributerEUID": "hf3849", 
                   "contributerName": "Hanna Flores", 
                },
                ],
                "Status": "Archived",
                "description": "this project good",    
            },
        ], 
    }    

### /allitems
Base endpoint: <Insert Endpoint Here> 

#### Get Request
Response body: 

    {
        "projects": [
            {
                "_id": "5e8695b0cb2a6e3de83a7321",
                "ownerEUID": "jm4839",
                "ownerName": "Jacob Murillo",
                "contributers": [
                {
                   "contributerEUID": "hf3849", 
                   "contributerName": "Hanna Flores", 
                },
                ],
                "Status": "Archived",
                "description": "this project good", 
            },
        ],
        "proposals": [
            {
                "_id": "5e8695b0cb2a6e3de83a7321",
                "ownerEUID": "jm4839",
                "ownerName": "Jacob Murillo",
                "contributers": [
                {
                   "contributerEUID": "hf3849", 
                   "contributerName": "Hanna Flores", 
                },
                ],
                "Status": "Archived",
                "description": "this project good",           
            },       
        ],
        "archive": [
            {
                "_id": "5e8695b0cb2a6e3de83a7321",
                "ownerEUID": "jm4839",
                "ownerName": "Jacob Murillo",
                "contributers": [
                {
                   "contributerEUID": "hf3849", 
                   "contributerName": "Hanna Flores", 
                },
                ],
                "Status": "Archived",
                "description": "this project good",    
            },
        ], 
    }    

### /login
Base endpoint: <Insert Endpoint Here> 

#### POST Request
Request body:

    {
        "username": "Jm4349",
        "password": 
    },
### /project-view
Base endpoint: <Insert Endpoint Here> 

### /create
Base endpoint: <Insert Endpoint Here> 

#### POST Request
Request body:
    
    {
        "project": [
            {
                "ownerEUID": "jm4839",
                "ownerName": "Jacob Murillo",
                "contributers": [
                {
                   "contributerEUID": "hf3849", 
                   "contributerName": "Hanna Flores", 
                },
                ],
                "Status": "Archived",
                "description": "this project good", 
            },
        ], 
    }

### /edit
Base endpoint: <Insert Endpoint Here> 

#### PUT Request
Request body:




