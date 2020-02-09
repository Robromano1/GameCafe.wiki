# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints
### Users
* GET /api/users - Shows all users
* GET /api/users/:id - Shows a specific user
* POST /api/users - sign up

## Session
* POST /api/session - log in
* DELETE /api/session - log out

## Servers
* GET /api/servers - All servers of the user
* GET /api/servers/:id - Shows a specific server the user is currently in
* POST /api/servers - Create a server
* DELETE - /api/servers/:id - Delete a specific server
* PATCH - /api/servers/:id - Update a server

## Messages
* GET - /api/messages - Shows all messages
* GET - /api/messages/:id - Shows a specific message
* POST - /api/messages - Creates a message
* PATCH - /api/messages/:id - Edit/update a specific message




