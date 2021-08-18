Help for **Greetings** Module:

## Available commands
#### General
- `/setwelcome` or `/savewelcome`: Set welcome
- `/setwelcome (on/off)`: Disable/enabled welcomes in your chat
- `/welcome`: Shows current welcomes settings and welcome text
- `/resetwelcome`: Reset welcomes settings

#### Welcome security
- `/welcomesecurity (level)`: Set welcome security level
- `/welcomesecurity (off/no/0)`: Disable welcome security
- `/setsecuritynote`: Customise the `"Please press button below to verify themself as human!"` text
- `/delsecuritynote`: Reset security text to defaults 

#### Welcome mutes
- `/welcomemute (time)`: Set welcome mute (no media) for X time
- `/welcomemute (off/no)`: Disable welcome mute

#### Purges
- `/cleanwelcome (on/off)`: Deletes old welcome messages and last one after 45 minutes
- `/cleanservice (on/off)`: Cleans service messages (user X joined)



## Settings images, gifs, videos, or stickers as welcome

Saving attachments on welcome is the same as saving notes with it, [read the notes help about it](/notes). But keep in mind what you have to replace `/save` to `/setwelcome`

## Adding buttons and variables to welcomes or security text
Buttons and variables syntax is same as [notes buttons and variables](/notes#notes-buttons-and-variables)

## Welcome security

### Available levels:
- `button`: Ask the user to press the "I'm not a bot" button
- `math`: Asking to solve a simple math query, few buttons with answers will be provided, only one will have the right answer
- `captcha`: Ask the user to enter captcha
{.grid-list}

If welcome security is enabled, the user will be welcomed with security text, if the user successfully verifies themself as a user, he/she will be welcomed also with welcome text in his PM (to prevent spamming in chat).

If the user didn't verify themself for 24 hours he/she will be kicked from the chat.
### Example:
- Get the welcome message without any formatting
-> /welcome raw