## General Information

The backend application is implemented as a micro-service architecture. The API follows a RESTful paradigm, making semantically correct use of `GET`, `POST`, `PATCH`, and `DELETE`. It also uses HTTP status codes to communicate errors.

All API calls include a top-level `error` object. The `error` object can either be `null`, or an object with two fields:

```javascript
{
    "status": Number,
    "message": String
}
```

Successful requests will have a `null` error object and failed requests will have a non-`null` error object. Thus, before operating on any response from an API call, make sure the response is JSON-parseable and that the `error` object is `null`. There are plenty of examples in the documentation, but here are two possible sample responses from calling `GET /app/api/v1/user`:

**Successful request**:
```javascript
{
    "error": null,
    "user": {
        "firstName": "John",
        "lastName": "Smith",
        "picture": "http://johnsmith.com/profile.jpg",
        "email": "jsmith@example.com",
        "year": 2,
        "major": "Cognitive Science",
        "points": 0
    }
}
```

**Unsuccessful request**:
```javascript
{
    "error": {
        "status": 401,
        "message": "Unauthorized"
    }
}
```

## API Versions

The API has a versioning system embedded in the URL to make cross-compatibility, simultaneous development/support, and future-proofing possible.

* [Version 1](https://github.com/ucladevx/membership-portal/wiki/API-Version-1)