# Restaurant_RESTApi
* [HTTP Verbs](#http-verbs)
* [Error handling](#error-handling)
* [Request & Response Examples](#all-endpoints-and-request/reponse-examples)
    * [Comps](#comps)
    * [Coupons](#coupons)
    * [Employees](#employees)
    * [Ingredients](#ingredients)
    * [MenuItems](#menuItems)
    * [Notifications](#notifications)
    * [Orders](#orders)
    * [Reviews](#reviews)
    * [Shifts](#Shifts)
    * [Tables](#tables)
    * [Tips](#tips)
    * [Users](#user)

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

### /comps
Base endpoint: https://dijkstras-steakhouse-restapi.herokuapp.com/comps

#### GET Request
Response body:

    {
        "comps": [
            {
                "_id": "5e8695b0cb2a6e3de83a7321",
                "employee_id": "5e8633fa467af70368376280",
                "menuItem_id": "5e8660d161b17c0004e46c8a",
                reason": "I comped this item because it was made wrong",
                "createdAt": "2020-04-03T01:47:28.470Z",
                "updatedAt": "2020-04-03T01:50:12.273Z",
                "__v": 0
            },
            {
                "_id": "5e8696a130bee63bacf02722",
                "employee_id": "5e850b90c849ed00047b4ec9",
                "menuItem_id": "5e850b90c849ed00047b4ec9",
                reason": "They were having a rough day",
                "createdAt": "2020-04-03T01:51:29.344Z",
                "updatedAt": "2020-04-03T01:51:29.344Z",
                "__v": 0
            }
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

