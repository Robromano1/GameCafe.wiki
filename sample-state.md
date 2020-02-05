```json
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "John Smith",
        image_url: "/images/user_img.png",
        previousServer: 1,
        servers: [1]
      },
     2: {
        id: 2,
        username: "Rick Roll",
        image_url: "/images/user2_img.png",
        previousServer: 2,
        servers: [2]
      },
    servers: {
      1: {
        id: 11,
        name: "The best server",
        description: "This is the best server in the world",
        userIds: [1,2],
        serverImage: "servers/image.png"   
      },
       2: {
        id: 2,
        name: "Tech Gurus",
        description: "We love all things tech",
        userIds: [3,4],
        serverImage: "servers/image2.png"   
      },  
    messages: { 
      1: {
        id: 1
        body: "This is the message",
        channelId: 1,
        userId: 2,
        created_at: "Feb 4, 10:19pm"
      },
      2: {
        id: 2
        body: "I love this server",
        channelId: 3,
        userId: 5,
        created_at: "May 4, 2:19pm"
      },
    }
    channels: {
      1: {
        id: 1,
        server_id: 1,
        name: "general",
        description: "Welcome to the general chat",
        messageIds: [4]
      },
      2: {
        id: 2,
        server_id: 3,
        name: "Gaming",
        description: "A channel dedicated to gaming",
        messageIds: [7]
      }
    messageReactions: {
      1: {
        id: 1,
        message_id: 2,
        reaction_id: 1,
        userId: 1
      },
      2: {
        id: 2,
        message_id: 3,
        reaction_id: 4,
        userId: 2
      }
    userRoles: {
      1: {
        id: 1,
        role: "admin",
        roleId: 1,
        userId: 1,
        serverId: 1
      },
      2: {
        id: 2,
        role: "not admin",
        roleId: 2,
        userId: 2,
        serverId: 2
      }
    },
  },
  ui: {
    loading: false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ["other error messages go here"]
  },
  session: { currentUserId: 25 }
}
```