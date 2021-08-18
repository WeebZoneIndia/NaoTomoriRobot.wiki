Help for **Warnings** Module:

You can keep your members from getting out of control using this feature!

## Available command
#### General (Admins)
- `/warn (?user) (?reason)` 

Use this command to warn the user! you can mention or reply to the offended user and add reason if needed
> Example: `/warn @username some reason`

- `/delwarns` or `/resetwarns`

This command is used to delete all the warns users got so far in the chat
> Example : `/delwarns @username`
#### Warnlimt (Admins)
- `/warnlimit (new limit)`

Not all chats want to give the same maximum warns to the user, right? This command will help you to modify default maximum warns. Default is 3
> Example : `/warnlimit 6`

> The new warn limit should be greater than 1 and less than 10,000

#### Warnaction (Admins)
- `/warnaction (mode - ban|mute|tmute) (?time)`

Well again, not all chats want to ban (default) users when exceeded maximum warns so this command will able to modify that.
	Current supporting actions are `ban` (default one), `mute`, `tmute`. The tmute mode requires `time` argument as you guessed.
> Example : `/warnaction tmute 20m` this will mute a user for 20 minutes.
and `/warnaction ban` also works!
#### Available for all users
- `/warns (?user)`

Use this command to know a number of warns and information about warns you got so far in the chat. To use yourself you don't require `user` argument.
> Example : `/warns @username` or just `/warns`