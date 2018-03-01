```javascript
const sampleState = {
  entities:{
    users: {1: {
      name: "", channel_ids: [], message_ids: [], dms: [], icon: blob, status: ""
    }, 2: {...}},

    channels: {3: {
      member_ids: [], message_ids: [], title: "", topic: "", purpose: "", public: true/false
    }, 4: {...}},

    dm: {10: {
      member_ids: [], message_ids: [], public: false
    }, 11:{...}},

    message: {5: {
      channel_id: 3, user_id: 1, body: ""
    }, 6: {...}}
  },


  errors:{
    login: ["Incorrect username/password combination"],
    message: ["You message is ${...} chars too long.", "Unsupported file format"]
  },

  session:{

  },

  ui:{
    modal: [none, "channel_search", "user_search", "user_profile", "create_dm", "create_channel", "invite members"],
    dropdown: ["search_bar"]
  }
}
```