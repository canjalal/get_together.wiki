# HTML
* `GET /` - `StaticPagesController#root`
# API Endpoints
## `session`
* `POST /api/session` - login
* `GET /api/session` - Get current user if someone is logged in
* `DELETE /api/session` - logout

## `users`
* `POST /api/users` - sign up
* `GET /api/users/:user_id` - get user's information
* `PATCH /api/users/:user_id` - update user's information

## `groups`
* `POST /api/groups` - create new group
* `GET /api/groups/:group_id` - return group's info, including users
* `PATCH /api/groups/:group_id/` - update group's information
* `GET /api/groups/` - return list of user's groups (joined groups)

## `events`
* `POST /api/events` - create new event
* `GET /api/events/:event_id` - return event's info
* `PATCH /api/events/:event_id` - update event
* `GET /api/events/` - return index of user's events

## `keywords`
* `GET /keywords` - return index of keywords