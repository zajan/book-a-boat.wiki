Each time user makes a new reservation of a boat, new Booking object is created.

| Booking object        |               |
| ------------- | ------------- |
| id            | int           |
| user          | User        |
| boat | Boat  |
| dateStart | LocalDate |
| dateEnd | LocalDate |

### Endpoints summary

[_GET_ /bookings](https://github.com/zajan/book-a-boat/wiki/Bookings#retrieve-all-bookings)

[_GET_ /boats/{boat_id}/bookings](https://github.com/zajan/book-a-boat/wiki/Bookings#retrieve-all-bookings-for-boat)

[_GET_ /me/bookings](https://github.com/zajan/book-a-boat/wiki/Bookings#retrieve-all-bookings-of-user)

[_POST_ /bookings](https://github.com/zajan/book-a-boat/wiki/Bookings#create-booking)


### Retrieve all bookings

Admin token required.

```
curl -X GET 'http://localhost:8080/bookings' \
-H 'Authorization: Bearer <token>' \
```

### Retrieve all bookings for boat

Admin token required.

```
curl -X GET 'http://localhost:8080/boats/{boat_id}/bookings' \
-H 'Authorization: Bearer <token>' \
```

| Path variables     |               |      |
| ------------- | ------------- |----- |
| boat_id     | id | id of boat |

### Retrieve all bookings of user

Returns all the booking of user based on token passed in header.

User token required.

```
curl -X GET 'http://localhost:8080/me/bookings' \
-H 'Authorization: Bearer <token>' \
```

### Create booking

Creates new booking for a chosen boat. Booking is assigned to user
whose token is passed in the header. If successfull, returns newly
created Booking object. If booking couldn't be created, returns 404
Error.

User token required.

```
curl -X POST 'http://localhost:8080/bookings/' \
-H 'Authorization: Bearer <token>' \
-H 'Content-Type: application/json' \
-d '{
"boatId":7,
"dateStart": "2021-06-30",
"dateEnd": "2021-06-30"
}'
```

| parameters    |     |              |               |
| ------------- | --- | ------------- |------------- |
| boatId        |  int   | REQUIRED | boat id |
| dateStart          |  String    | REQUIRED        |  start date in 'yyyy-MM-dd' format     |
| dateEnd          |  String    | REQUIRED       |  end date in 'yyyy-MM-dd' format   |
