### `GET /app/api/v1/leaderboard`

This route requires authentication. It returns the leaderboard of users, automatically arranged by descending number of points. The response contains a `leaderboard` property, which is an array of `user` objects (with a limited subset of user information). Each `user` object in the `leaderboard` array has the following schema:

```javascript
{
    firstName: String,
    lastName: String,
    picture: String,
    points: Number
}
```

An example request for the leaderboard:

```bash
$ curl -H "Authorization: Bearer <token>" localhost/app/api/v1/leaderboard
{
    "error": null,
    "leaderboard": [
        {
            "firstName": "Abdul",
            "lastName": "Taheri",
            "picture": "http://path.to/image/for/abdul",
            "points": 135
        },
        {
            "firstName": "Nina",
            "lastName": "Kim",
            "picture": "http://path.to/image/for/nina",
            "points": 130
        },
        {
            "firstName": "Emma",
            "lastName": "Vasquez",
            "picture": "http://path.to/image/for/emma",
            "points": 125
        }
    ]
}
```
