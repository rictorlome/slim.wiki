```javascript
const sampleState = {
  entities:{
    users: {1: {
      name: "", channel_ids: [], message_ids: [], icon: blob, status: ""
    }, 2: {...}},

    channels: {3: {
      member_ids: [], message_ids: [], title: "", isDm: true/false, public: true/false
    }, 4: {...}},

    message: {5: {
      channel_id: 3, author_id: 1, body: ""
    }, 6: {...}}
  },


  errors:{
    session: ["Invalid credentials", "Password must be more than 6 characters"],
    message: ["You message is ${...} chars too long.", "Unsupported file format"]
  },

  session:{
    currentUser: null/{id: 1, username: ''}
  },

  ui:{
    modal: [none, "channel_search", "user_search", "user_profile", "create_dm", "create_channel", "invite members"],
    dropdown: ["search_bar"]
  }
}
```