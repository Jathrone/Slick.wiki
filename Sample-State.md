```javascript
{
  entities: {
    workspaces: {
      1: {
        id: 1,
        name: Wikipedia,
        creator_email:  "jason.li.feed@gmail.com"
      }
    },
    channels: {
      1: {
        creatorId: 11,
        id: 1,
        name: "the future is wild",
        isMuted: false
      },
      2: {
        creatorId: 11,
        id: 2,
        name: "announcements",
        isMuted: true
      },
      3: {
        creatorId: 11,
        id: 3,
        name: "journal club",
        isMuted: false
      }
    },
    directMessages: {
      11: {
        creatorId: 11,
        id: 1,
        isMuted: false    
      },
      25: {
        creatorId: 25,
        id: 2,
        isMuted: false
      }
    },
    messages: {
      1: { 
        id: 1,
        senderId: 11,
        parentType: "channel",
        parentContainerId: 1,
        createdAt: 2019-01-01-12:12:12,
        body: "woah can anyone see the future right now? this is trippy"
      },
      2: {
        id: 2,
        senderId: 25,
        parentType: "message",
        parentContainerId: 1,
        createdAt: 2019-01-01-12:12:25,
        body: "no way man you too?!?"
      }
    },
    users: {
      25: {
        id: 25,
        workspace_id: 1,
        display_name: "Jathrone",
        email: "jason.li.feed@gmail.com"
      }
    }
  },
  ui: {
    loading: false,
    currentChat: {
      chatType: "channel",
      chatId: 1, 
      numSubscribers: 2
    },
  },
  errors: {
    session: []
  },
  session: { currentUserId: 25 }
}
```