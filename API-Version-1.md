The version ID of this version is `v1`. You'll see it in paths such as `/app/api/`**`v1`**`/user`.

## Public APIs

Public APIs can be accessed without a token.

- [Authentication](https://github.com/ucladevx/membership-portal/wiki/API-Version-1:-Authentication) (`/app/api/v1/auth`)
- [Server Health](https://github.com/ucladevx/membership-portal/wiki/API-Version-1:-Server-Health) (`/app/api/v1/health`)

## Protected APIs

Protected APIs must set an `Authorization` header and provide a valid token.

- [User](https://github.com/ucladevx/membership-portal/wiki/API-Version-1:-User) (`/app/api/v1/user`)
- [Events](https://github.com/ucladevx/membership-portal/wiki/API-Version-1:-Events) (`/app/api/v1/event`)
- [RSVP](https://github.com/ucladevx/membership-portal/wiki/API-Version-1:-RSVP) (`/app/api/v1/rsvp`)
- [Attendance](https://github.com/ucladevx/membership-portal/wiki/API-Version-1:-Attendance) (`/app/api/v1/attendance`)
- [Leaderboard](https://github.com/ucladevx/membership-portal/wiki/API-Version-1:-Leaderboard) (`/app/api/v1/leaderboard`)

## Partially Protected APIs

Partially Protected APIs have a combination of Protected routes and Public routes (refer above).

- [Images](https://github.com/uclaacm/membership-portal/wiki/API-Version-1:-Images) (`/app/api/v1/image`)
