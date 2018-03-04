## MVP List

Slim, a Slack imitation, is a chat app that allows users to make accounts and send each other messages via channels or direct messages.

### 1. Hosting on Heroku (0.25 days)

### 2. New account creation, login, and guest/demo login (2 days)
- Migrate users table to DB.
- Add users and sessions controllers.
- Add users and session slices to state.
- Code up relevant APIUtil, reducer, action creators.
- Implement full stack auth with bootstrapping.
- Implement signup and login components and frontend routes
- Style signup forms.

### 3 + 4. Channels + DMs (3 days)
- Migrate channels and participations tables to DB.
- Add relevant controller actions (create channel, get user's channels, join channel, leave channel)
- Add channels slice to state, channel reducer, channel action creators.
- Update users state, reducer, and action creators to include reference to channels.
- Create channel table component (populated with user's channels).
- Add create a channel form.
- Style channel table and new channel forms.

### 5. Live chat messages (2 days)
- Migrate messages to DB
- Add relevant controller actions (create new message, get all messages in channel)
- Add messages slice to state, reducer, and action creators. (Include REMOVE_CHANNEL in this reducer). 
- Create New Message Form component at bottom of window.
- Subscribe all members of channel to new posts via ActionCable.
- Style message component.
- Create daybox component to house messages.
- Style daybox.

### 6. Search users (1 day)
- Add index controller to UsersController, add action creator for async GET requests.
- Add user search bar to upper nav.
- Add dynamically populated UsersIndex dropdown modal.
- Add functionality to create new DM on click.
- Style modal.

### 7. A production README(0.5 days)

### 8. BONUS
- Add status to participations. (Pending vs Member)
- Add reactions to messages.
- Add emojis to messages.
- Add custom titles and statuses to channels. (But not to DMs).
- Add search ALL channels.