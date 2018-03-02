# **Slim routes**
---
## Frontend Routes

* `/`
* `/signin`
* `/signup`
* `/channels/:id`
---
## API Endpoints

### `users`
* `GET /api/users` returns all users for user search
* `POST /api/users` on sign up

### `channels`
* `GET /api/channels` returns all channels for channel search
* `POST /api/channels` create a new channel or dm

### `messages`
* `GET /api/channels/:id/messages` returns all messages in a channel
* `POST /api/channels/:id/messages` adds message to a channel
* `PATCH /api/messages/:id` edits a message

### `participations`
* `POST /api/participations` join a channel or dm
* `DELETE /api/participations` leave a channel or dm


