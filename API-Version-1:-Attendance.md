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

This route requires authentication. It records a user's attendance to a particular event and awards them its points. The route also rejects double-attendance, attendance before/after the event, requests for invalid events, and incorrect attendance codes.

The body must be a JSON request with a top-level field `event`, which has an `attendanceCode` property, specifying the attendance code the user entered (event lookup will be automatic), as follows:

```javascript
{
    event: {
        attendanceCode: "attendance code here"
    }
}
```

If the request was successful, a top-level `event` field and a `null` `error` field will be returned. The `event` field gives details about the event that matched the code and was marked as attended. Otherwise, the errors that this call can throw are (`[error.status] error.message`):

- **`[400] An event with that attendance code doesn't exist`**
- **`[200] You can only enter the attendance code during the event`**
- **`[200] You have already attended this event`**