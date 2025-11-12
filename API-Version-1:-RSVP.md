### `GET /app/api/v1/rsvp/:uuid?`

This route requires authentication. It performs two tasks:

- **If `uuid` is specified** (admin-only): Returns a list of all RSVP records for an event with that UUID, **including full user profiles** (name, email, etc.) for each RSVP. This is restricted to admin users only. Non-admin users will receive a `403 Forbidden` error.
- **If `uuid` is not specified**: Returns a list of all RSVP records for the currently-authenticated user (or an empty list if the user has not RSVPed to any events). This returns basic RSVP data without expanded user profiles.

#### RSVP Record Format

When querying **user's own RSVPs** (no UUID), an `rsvp` record is given in the following format:

```javascript
{
    // UUID of this RSVP record
    uuid: String,
    // UUID of the user who RSVPed
    user: String,
    // UUID of the event RSVPed to
    event: String,
    // date of RSVP (UTC-formatted Date String)
    date: Date
}
```

When querying **event RSVPs** (with UUID, admin-only), an `rsvp` record includes full user profile data:

```javascript
{
    // UUID of this RSVP record
    uuid: String,
    // Full user profile object
    user: {
        uuid: String,
        firstName: String,
        lastName: String,
        email: String,
        picture: String,
        year: Number,
        major: String,
        points: Number
    },
    // UUID of the event RSVPed to
    event: String,
    // date of RSVP (UTC-formatted Date String)
    date: Date
}
```

#### Response Format

If the request was successful, it returns a `null` top-level `error` object and an array of `rsvp` records in a top-level `rsvps` property:

```javascript
{
    error: null,
    rsvps: [
        {
            ...
        }, ...
    ]
}
```

#### Example: Get User's Own RSVPs

```bash
$ curl -H "Authorization: Bearer <token>" localhost/app/api/v1/rsvp
{
    "error": null,
    "rsvps": [
        {
            "uuid": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
            "user": "e5f6a7b8-9012-34cd-ef56-7890abcdef12",
            "event": "c9d0e1f2-3456-78ab-9012-34567890cdef",
            "date": "2025-11-10T18:30:00.000Z"
        }, ...
    ]
}
```

#### Example: Get Event RSVPs (Admin Only)

```bash
$ curl -H "Authorization: Bearer <admin-token>" localhost/app/api/v1/rsvp/c9d0e1f2-3456-78ab-9012-34567890cdef
{
    "error": null,
    "rsvps": [
        {
            "uuid": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
            "user": {
                "uuid": "e5f6a7b8-9012-34cd-ef56-7890abcdef12",
                "firstName": "John",
                "lastName": "Doe",
                "email": "johndoe@g.ucla.edu",
                "picture": "https://example.com/picture.jpg",
                "year": 3,
                "major": "Computer Science",
                "points": 150
            },
            "event": "c9d0e1f2-3456-78ab-9012-34567890cdef",
            "date": "2025-11-10T18:30:00.000Z"
        }, ...
    ]
}
```

### `POST /app/api/v1/rsvp/add`

This route requires authentication. It records a user's RSVP to a particular event. The route rejects RSVPs to events that have already started, duplicate RSVPs, and requests for invalid events.

The body must be a JSON request with a top-level field `event`, which has a `uuid` property specifying the event to RSVP to:

```javascript
{
  event: {
    uuid: "event-uuid-here";
  }
}
```

#### Successful Response

If the request was successful, it returns:

```javascript
{
    error: null,
    success: true,
    message: "Successfully RSVPed to event",
    event: {
        // full event object details
        ...
    }
}
```

#### Possible Errors

- **`[400] Event UUID is required`** - No event UUID was provided
- **`[200] Event not found`** - The specified event UUID doesn't exist
- **`[200] Cannot RSVP to an event that has already started`** - The event start time has passed
- **`[200] You have already RSVPed to this event`** - User has already RSVPed to this event

### `DELETE /app/api/v1/rsvp/:uuid`

This route requires authentication. It cancels a user's RSVP to a particular event. The route rejects cancellations for events that have already started, cancellations for events the user hasn't RSVPed to, and requests for invalid events.

The UUID parameter specifies the event UUID (not the RSVP UUID) to cancel the RSVP for.

#### Successful Response

If the request was successful, it returns:

```javascript
{
    error: null,
    success: true,
    message: "Successfully cancelled RSVP",
    event: {
        // full event object details
        ...
    }
}
```

#### Possible Errors

- **`[400] Event UUID is required`** - No event UUID was provided
- **`[200] Event not found`** - The specified event UUID doesn't exist
- **`[200] Cannot cancel RSVP to an event that has already started`** - The event start time has passed
- **`[200] You have not RSVPed to this event`** - User hasn't RSVPed to this event
