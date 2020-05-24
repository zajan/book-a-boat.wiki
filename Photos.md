Photo files of boats are stored in memory.
For each photo file there is a photo object in database which is
storing basic information about them.
Photo object stores photo file name, id of boat to which it is
assigned and if it's a default photo.
When user is adding a new photo, photo object is created automatically.


| Photo object        |               |
| ------------- | ------------- |
| id            | int           |
| name          | String        |
| boatId | int  |
| isDefault | boolean |

### Endpoints summary

[_GET_ photos/{name}](https://github.com/zajan/book-a-boat/wiki/Photos#retrieve-photo)

[_GET_ /boats/{boat_id}/default-photo](https://github.com/zajan/book-a-boat/wiki/Photos#get-default-photo-for-a-boat)

[_POST_ /boats/{boat_id}/default-photo/{photo_name}](https://github.com/zajan/book-a-boat/wiki/Photos#set-photo-as-default)

[_DELETE_ /photos/{name}](https://github.com/zajan/book-a-boat/wiki/Photos#delete-photo-by-name)

### Retrieve photo

Returns a photo file with a given name. If there is no photo with such
name, returns 404 Error.

No authentication required.

```
curl -X GET 'http://localhost:8080/photos/{name}' \
```
| Path variables     |               |      |
| ------------- | ------------- |----- |
| name          | String       | name of photo file (e.g. photo.jpg)    |

### Get default photo for a boat

Each boat can have one default photo which can be displayed as its
profile photo. When no default photo found, returns 404 Error.

No authentication required.

```
curl -X GET 'http://localhost:8080/boats/{boat_id}/default-photo' \
```
| Path variables     |               |      |
| ------------- | ------------- |----- |
| boat_id     | id | id of boat |


### Set photo as default

Set photo as default for chosen boat. When there is no photo of this
boat with such name, returns 404 Error.

Admin token required.


```
curl -X POST 'http://localhost:8080/boats/{boat_id}/default-photo/{photo_name}'
\
-H 'Authorization: Bearer <token>'
```

| Path variables     |               |      |
| ------------- | ------------- |----- |
| photo_name          | String       | name of photo file (e.g. photo.jpg)     |
| boat_id     | id | id of boat |


### Delete photo by name

Delete photo file and its photo object.

Admin token required.


```
curl -X DELETE 'http://localhost:8080/photos/{name}' \
```
| Path variables     |               |      |
| ------------- | ------------- |----- |
| name          | String       | name of photo file (e.g. photo.jpg)    |

