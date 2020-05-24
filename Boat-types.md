
Each boat must be assigned to one of existing boat types.



| BoatType object  |  |
| ------------- | ------------- |
| id  | int  |
| name  | String  |

### Endpoints summary

[_GET_ /boat-types](https://github.com/zajan/book-a-boat/wiki/Boat-types/_edit#retrieve-boat-types)

[_POST_ /boat-types](https://github.com/zajan/book-a-boat/wiki/Boat-types/_edit#create-boat-type)



### Retrieve boat types

Return list of boat types.

No authentication required.


```
curl -X GET 'http://localhost:8080/boat-types/'
```
*no parameters*


Example response:
```
{
    "timestamp": "2020-05-04T18:32:51.186+0000",
    "status": 404,
    "error": "Not Found",
    "message": "No message available",
    "path": "/boat-types"
}
```



### Create boat type

Creates a boat type. If boat type was created successfully returns new
boat type object.

Admin token is required.

```
curl -X POST 'http://localhost:8080/boat-types \

-H 'Authorization: Bearer <generated token>' \
-H 'Content-Type: application/json' \
-d '{"name":"Motorboat"}'
```

| parameters    |               |           |                                 |
| ------------- | ------------- |-----------|--------------|
| **name**      | String        | REQUIRED  | name of the boat type
       |



Example response
```
{
    "id": 89,
    "name": "Motorboat"
}
```