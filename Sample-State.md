```javascript
{
  entities: {
    channels: {
      1: {
        id: 1,
        name: "the future is wild",
        isMuted: false
      },
      2: {
        id: 2,
        name: "announcements",
        isMuted: true
      },
      3: {
        id: 3,
        name: "journal club",
        isMuted: false
      }
    },
    directMessages: {
      11: {
        id: 11,
        username: "cloudnine",
        isMuted: false    
      },
      25: {
        id: 25,
        username: "OnePunchMan",
        isMuted: false
      }
    },
    currentChat: {
      chatType: "channel",
      chatId: 1, 
      numSubscribers: 2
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
    starredItems: {
      2: {
        id: 2,
        starrerId: 25,
        item_id: 1
    },
    userReacts: {
      1: {
        id: 1,
        reactorId: 11,
        reactId: 2
      }
    },
    reactEmojis: {
      2: {
        id: 2,
        image_url: /assets/images/happiness.png
      }
    }
  },
  ui: {
    loading: true/false
  },
  session: { currentUserId: 25 }
}
```