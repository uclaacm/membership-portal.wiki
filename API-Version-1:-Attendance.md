### `GET /app/api/v1/attendance/:uuid?`

This route requires authentication. It performs two tasks:

- If `uuid` is specified, it returns a list of all attendance records for an event with that UUID (or an empty list if no such event or the event was not attended by anyone)
- If `uuid` is not specified, it returns a list of all attendance records for the currently-authenticated user (or an empty list if the user has not attended any events)

An `attendance` record is given in the following format:

```javascript
{
    // UUID of this record
    uuid: String,
    // UUID of the user who attended this event
    user: String,
    // UUID of the event attended
    event: String,
    // date of attendance (UTC-formatted Date String)
    date: Date
}
```

If the request was successful, it returns a `null` top-level `error` object and an array of `attendance` records in a top-level `attendance` property:

```javascript
{
    error: null,
    attendance: [
        {
            ...
        }, ...
    ]
}
```

### `POST /app/api/v1/attendance/attend`

