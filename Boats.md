Object representing a boat.


| Boat object        |               |
| ------------- | ------------- |
| id            | int           |
| name          | String        |
| description | String  |
| boatType    | [BoatType](https://github.com/zajan/book-a-boat/wiki/Boat-types)|
| length | int |
| people | int |
| power  | int |
| year    | int |
| photos | Set < [Photo](https://github.com/zajan/book-a-boat/wiki/Photos) > |
| isCertificateNeed | boolean |

### Endpoints summary

[_GET_ /boats](https://github.com/zajan/book-a-boat/wiki/Boats#retrieve-boats-list)

[_GET_ /boats/{boat_id}](https://github.com/zajan/book-a-boat/wiki/Boats#retrieve-boat-by-id)

[_POST_ /boats](https://github.com/zajan/book-a-boat/wiki/Boats#create-boat)

### Retrieve boats list
Retrieve list of boats, optionally with pagination and filtering.

No authentication required.

```
curl -X GET 'http://localhost:8080/boats?name=mint&page=0&size=5' \
```

**Path variables** (all optional)

| filtering     |               |      |
| ------------- | ------------- |----- |
| name          | String        | name of boat     |
| boatType      | String        | name of boat type     |
| priceFrom    | int            | minimal price of rent (per day)     |
| priceTo      | int            | maximal price of rent (per day)     |
| isCertificateNeed | boolean        | if true, retrieves boats only where certificate is needed |

| paginatination     |               |      |
| ------------- | ------------- |----- |
| size          | int        | describes how many boat objects are
retrieved for one page |
| page          | int        | starting from 0, total number of pages
depends on how many boats are in db and on size parameter   |

Example response:

```
{
    "content": [
        {
            "id": 7,
            "name": "Mint",
            "description": "Example description",
            "boatType": {
                "id": 2,
                "name": "Motorboat"
            },
            "people": 8,
            "price": 300,
            "power": 60,
            "year": 2001,
            "length": 6,
            "photos": [],
            "certificateNeed": true
        },
        {...},
        {...}
    ],
    "pageable": {
        "sort": {
            "sorted": false,
            "unsorted": true,
            "empty": true
        },
        "pageNumber": 0,
        "pageSize": 5,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 1,
    "totalElements": 4,
    "last": true,
    "first": true,
    "numberOfElements": 4,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "empty": false
}
```

### Retrieve boat by id

Retrieve boat object by its id. If no boat with given id was found
returns 404 Error.

No authentication required.

```
curl -X GET 'http://localhost:8080/boats/{id}' \
```

| Path variables     |               |      |
| ------------- | ------------- |----- |
| id          | int        | boat id     |


Example response

```
{
            "id": 7,
            "name": "Mint",
            "description": "Example description",
            "boatType": {
                "id": 2,
                "name": "Motorboat"
            },
            "people": 8,
            "price": 300,
            "power": 60,
            "year": 2001,
            "length": 6,
            "photos": [],
            "certificateNeed": true
        }
```

### Create boat

Creates new boat object. Optionally with photos.

Admin token is required.

```
curl -X POST 'http://localhost:8080/boats' \
-H 'Authorization: Bearer <generated token>' \
-H 'Content-Type: multipart/form-data' \
-F 'photos=@/C:/Users/Desktop/photo.jpg' \
-F 'boat={

        "name": "Example boat",
        "description": "Example description.",
        "boatType":  {
        "id": 6
         },
        "people": 2,
        "price": 50,
        "power": 10,
        "year": 2005,
        "length": 3,
        "certificateNeed": false
    }'
```
Content type of this request is mutlipart/form-data. 'boat' part is
necessary, 'photos' part is optional. Returns newly created boat if
successful.
There can be multiple 'photos' part in one request.

| parameters    |     |              |               |
| ------------- | --- | ------------- |------------- |
| photos        |  MultipartFile[]   |  | photos for new boat |
| boat          |[Boat](https://github.com/zajan/book-a-boat/wiki/Boats) | REQUIRED  |  new boat object     |
| boat.name          |  String    | REQUIRED       |  boat name    |
| boat.description | String  | | boat description |
| boat.boatType    | [BoatType](https://github.com/zajan/book-a-boat/wiki/Boats) | REQUIRED | type of boat  |
| boat.people | int |  | maximal number of people on the boat |
| boat.price  | int | REQUIRED | boat price (for 1 day) |
| boat.year   | int |  | boat production year |
| boat.length | int | | length of boat |
| boat.certificateNeed | boolean | | if true, certificate is needed to rent this boat |

Example response:

```
{
        "id": 12
        "name": "Example boat",
        "description": "Example description.",
        "boatType":  {
        "id": 6
         },
        "people": 2,
        "price": 50,
        "power": 10,
        "year": 2005,
        "length": 3,
        "photos": [
                {
                    "id": 21,
                    "name": "fcb635c8-268b-41c9-b996-a3cfa5f06746.jpg",
                    "boatId": 12,
                    "default": false
                }
            ]
        "certificateNeed": false
    }
```
