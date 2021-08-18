Help for **AntiFlood** module:

Do you know how sometimes, people join, send 100 messages, and ruin your chat? With antiflood, that happens no more!

Antiflood allows you to take action on users that send more than x messages in a row.

## Admin Commands:
- /antiflood: Gives you the current configuration of antiflood in the chat
- /antiflood off: Disables Anti flood
- /setflood (limit): Sets flood limit

Replace (limit) with an integer, should be less than 200. When setting up, Nao would ask you to send expiration time, if you don't understand what this expiration time is for? The user who sends a specified limit of messages consecutively within this TIME would be kicked, banned whatever the action is. if you don't want this TIME, want to take action against those who exceed the specified limit without mattering TIME INTERVAL between the messages. you can reply to question with 0

### Configuring the time:
- 2m = 2 minutes
- 2h = 2 hours
- 2d = 2 days

### Example:
- Me: /setflood 10
- Nao: Please send expiration time [...]
- Me: 5m (5 minutes)
DONE!

> /setfloodaction (action): Sets the action to be taken when a user exceeds the flood limit

Currently supported actions:
ban, 
mute, 
kick, 
More soon™