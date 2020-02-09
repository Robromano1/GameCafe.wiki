Components are organized as follows: 
* Root
  * App
    * Navbar
    * Direct Messages
    * Main Component
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.
* /
  * splash
* /login
  * sessionForm
* register
  * sessionForm
* /servers
  * serverIndex
    * channelIndex
* /users/:userId
  * HomeComponent
  * serverIndex
* /servers/new
  * ServerForm
* /servers/:serverId
  * ServerShow
* /server/:serverId/edit
  * ServerForm
* /servers/serverId/channels
  * /servers/:serverId/channelIndex
* /servers/:serverId/channels/new
  * ChannelForm
* /servers/:serverId/channels/:channelId/edit
  * ChannelForm
* /servers/:serverId/channels/:channelId
  * ChannelShow

