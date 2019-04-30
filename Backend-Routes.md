# HTML
* `GET / StaticPagesController#root`
# API endpoints
### workspaces
* `GET /api/workspaces/:id` get workspace details 
* `POST /api/workspaces` create new workspace
* `DELETE /api/workspaces/:id` delete workspace
### users
* `GET /api/users/:id` see details on user
* `DELETE /api/users/:id` delete account
* `PATCH /api/users/:id` edit account
* `POST /api/users` create new user
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### direct_messages
* `GET /api/direct_messages` get all direct message name
* `GET /api/direct_messages/:id` get messages and details for one direct message
* `POST /api/direct_messages` create new direct message
### channels
* `GET /api/channels` get all channel names
* `GET /api/channels/:id` get messages and details for one channel
* `POST /api/channels` create new channel
* `PATCH /api/channels/:id` modify existing channel (change description, add users, etc)
* `DELETE /api/channels/:id` delete channel
### messages
* `GET /api/messages/:id/messages` (for thread messages; other messages should load with corresponding channels and direct messages)
* `POST /api/channels(direct_messages)/:id/messages` create new message
* `EDIT /api/messages/:id` edit message
* `DELETE /api/messages/:id` delete message
### reacts
* `CREATE /api/messages/:id/reacts` add react
* `DELETE /api/reacts/:id` delete react
