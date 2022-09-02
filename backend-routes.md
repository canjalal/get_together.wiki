# HTML
* `GET /` - `StaticPagesController#root`
# API Endpoints
## `session`
* `POST /api/session` - login
* `GET /api/session` - Get current user if someone is logged in
* `DELETE /api/session` - logout

## `users`
* `POST /api/users` - sign up
* `GET /api/users/:userId` - get user's information
* `PATCH /api/users/:userId` - update user's information

## `groups`
* `POST /api/groups` - create new group
* `GET /api/groups/:groupID` - return group's info
* `PATCH /api/groups/:groupID` - update group's information
* `GET /api/groups/:groupID/users` - get index of group's users
* `GET /api/groups/` - return list of user's groups

## `events`
* `POST /api/events` - create new event
* `GET /api/events/:eventId` - return event's info
* `PATCH /api/events/:eventId` - update event
* `GET /api/events/` - return index of user's events