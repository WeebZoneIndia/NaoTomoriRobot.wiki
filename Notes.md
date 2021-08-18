Help for **Notes** Module:

Sometimes you need to save some data, like text or pictures. With notes, you can save any type of Telegram data in your chats.
Also notes perfectly working in PM with Nao.

## Available commands
- `/save (name) (data)`: Saves the note.
- `#(name)` or `/get (name)`: Get the note registered to that word.
- `/clear (name)`: deletes the note.
- `/notes` or `/saved`: Lists all notes.
- `/noteinfo (name)`: Shows detailed info about the note.
- `/search (search pattern)`: Search text in notes
- `/clearall`: Clears all notes

### Only in groups
- `/privatenotes <on/off>`: Redirect user in PM to see notes
- `/cleannotes <on/off>: Will clean old notes messages`

## Examples

An example of how to save a note would be via:
`/save data This is an example note!`
Now, anyone using `/get data`, or `#data` will be replied to with `This is example note!`.

## Saving pictures and other non-text data

If you want to save an image, gif, or sticker, or any other data, do the following:
`/save word` while replying to a sticker or whatever data you'd like. Now, the note at `#word` contains a sticker which will be sent as a reply.

![Example saving picture](https://imgur.com/MEXBqMw.jpg=x400)

You can also add captions for pictures, just add caption text after `/save word` like:

![Example saving picture with caption](https://i.imgur.com/6fNmtql.png=x500)


## Saving notes from other Marie style bots
Sophie can save notes from other bots, just reply `/save` on the saved message from another bot, saving pictures and buttons supported as well.

## Retrieving notes without the formatting
To retrieve a note without the formatting, use `/get (name) raw` or `/get (name) noformat`
This will retrieve the note and send it without formatting it; getting you the raw note, allowing you to make easy edits.

## Removing many notes per one request
To remove many notes you can use the /clear command, just place all note names which you want to remove as argument of the command, use | as a separator, for example:
`/clear note1|note2|note3`
![removing_many_notes.png](/removing_many_notes.png)

## Notes aliases
You can save notes with many names, for example:
![note_aliases_save.png](/note_aliases_save.png)
That will save a note with 3 different names, by any you can `/get` note, that can be useful if users in your chat trying to get notes which exits by other names.

## Searching notes
### Searching by note name
You can search by notenames by using `/notes (search pattern)`
![using_notes_cmd_pattern_search.png](https://gitlab.com/SophieBot/documentations/-/raw/master/using_notes_cmd_pattern_search.png=x500)
### Searching by text
You can also use a `/search (search pattern)` command to find notes which have your pattern.
![search_notes_f.png](https://gitlab.com/SophieBot/documentations/-/raw/master/search_notes_f.png)

## Notes buttons and variables
Notes support inline buttons, read the [help page about buttons](buttons) to get started with using it.
Variables are special words that will be replaced by actual info like if you add `{id}` in your note it will be replaced by user ID which asked note, read the [help page about variables](variables)

## Notes formatting and notes settings
Every note can contain special settings, for example, you can change the formatting method to HTML by `%PARSEMODE_HTML` and fully disable it by `%PARSEMODE_NONE`
### Notes settings list
- `%PARSEMODE_(HTML, NONE)`: Change the note formatting
- `%PREVIEW`: Enables the links preview in the saved note

![](https://i.imgur.com/oR7HI5X.png)