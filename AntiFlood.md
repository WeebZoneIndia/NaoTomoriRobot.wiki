Help for **AntiFlood** module:

The filter module is great for everything! filter in here is used to filter words or sentences in your chat - send notes, warn, ban those! 
### General (Admins)
- `/addfilter (word/sentence)`
{.grid-list}

As in command, this is used to add a filter. To avoid hassle when setting up the filter, Sophie will take you through an interactive setup!

As of now, there are 6 actions that you can do -

- `Send a note`
- `Warn the user`
- `Ban the user`
- `Mute the user`
- `tBan the user`
- `tMute the user`

> A filter can support multiple actions!

Ah if you don't understand what these actions are for? - actions say bot what to do when the given `word/sentence` is triggered

### Example of setting up a filter
 
Step for setting each action differs - most of the identical!
Here we are setting up a filter for the word `foo`
![filter_setup.png](https://gitlab.com/SophieBot/documentations/-/raw/master/filter_setup.png)
Actions except `send a note` , `tmute the user` , `tban the user` are directly saved. These exceptional actions like `send a note` require the note that needs to be sent. Similarly `tmute the user` and `tban the user` requires time

**Saving filter with action `Send a note`**

Here, I will save `foo` filter with action `Send a note`, My note name is `note` and it contains text `bar`, after clicking the `Send a note` button - This is how I set up `foo` filter 
![saving_note_filter.png](https://gitlab.com/SophieBot/documentations/-/raw/master/saving_note_filter.png)
It was that easy, right? Now look how to set up `tBan the user` or `tMute the user` - Both follow the same procedure

**Saving filter with action `tBan the user`**

I will set up `foo` filter with action `tBan the user` or `tMute the user` for `10m` (10 minutes), after clicking a button -
![saving_time_filter.png](https://gitlab.com/SophieBot/documentations/-/raw/master/saving_time_filter.png)
Again that was so easy too 😉

######
- `/delfilter (filter)`

Ah, you don't like your filter? Use this command to delete the filter
> **Example**
> 
> Here I gonna delete my `foo` filter - It just need `/delfilter foo`!
>
> If there's more than one action for a word/sentence, Sophie will give you options and you can select which one you want to delete

### Available for all users

- `/filters` or `/listfilters`
{.grid-list}

Do you want to know all filters of your chat/ chat you joined? Use this command. It will list all filters along with specified actions!