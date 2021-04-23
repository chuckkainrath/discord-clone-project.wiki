# API-Route

## MessageBoard
An authorized user can access and create messages as well as replies.

    * GET    /api/groups/:groupId/message-board
    * POST   /api/groups/:groupId/message-board
    * GET    /api/groups/:groupId/message-board/:messageId
    * POST   /api/groups/:groupId/message-board/:messageId

## Server Routes
| Method   | Route   | Purpose               |
| -------------- | ----------- | --------------------- |
| GET          | /servers     | Get all servers |
| GET           | /servers/:server_id     |  Get a single server  |
| POST       | /servers     | Create a server     |
| PUT          | /servers/:server_id     | Edit a server    |
| DELETE | /servers/:id   | Delete a server            |


## Channel Routes
| Method   | Route   | Purpose               |
| -------------- | ----------- | --------------------- |
| GET          | /servers/:server_id/channels/     | Get all channels in a server |
| GET           | /servers/:server_id/channels:channel_id     |  Get messages from a channel  |
| POST       | /servers/:server_id/channels    | Create a channel    |
| POST          | /servers/:server_id/channels/:channel_id   | Create a message |
| PUT | /servers/:server_id/channels/:channel_id | Edit a channel |
| PUT | /servers/:server_id/channels/:channel_id/:message_id | Edit a message |
| DELETE | /servers/:server_id/channels/:channel_id | Delete a channel |
| DELETE      | /servers/:server_id/channels/:channel_id/:message_id   | Delete a message       |
