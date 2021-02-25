# Greenlight Project Portal
* [HTTP Verbs](#http-verbs)
* [Error handling](#error-handling)
* [Request & Response Examples](#all-endpoints-and-request/reponse-examples)
    * [Projects](#projects)
    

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
        "new_projects": [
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
        "archived_projects": [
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
           
        ]

    }    

To GET all comps for a specific employee request from /employees/{employee_id} where {employee_id} is replaced with a valid employee id
    

#### POST Request
Request body:
    
    {
    	"employee_id": "5e850b90c849ed00047b4ec9",
    	"menuItem_id": "5e865ed02eccf8000445d5f2",
        "reason": "I comped this item because it was made wrong"
    }

#### PUT Request
Send request to /ingredients/{ingredient_id}    
Request body:
    
    [
    	{"propName":"employee_id", "value":"5e8633fa467af70368376280"},
    	{"propName":"menuItem_id", "value":"5e8660d161b17c0004e46c8a"}
    ]

#### DELETE Request  
Request body:

