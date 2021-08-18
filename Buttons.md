Here you will know how to set up buttons in your note, welcome note, etc..

# Buttons

There are different types of buttons!
> Due to current Implementation adding invalid button syntax to your note will raise errors! This will be fixed in the next major version
{.is-danger}


## . Button Note

> Don't confuse this title with notes with buttons 😜
{.is-info}

This type of button will allow you to show specific notes to users when they click on buttons!  

You can save notes with button notes without any hassle by adding the below line to your note ( Don't forget to replace `notename` according to you 😀)

`[Button Name](btnnote:notename)`

> **Example**
> Here we gonna save a note `patches` with **buttonnote** - which will have two buttons for another notes `patchV1` and `patchV2`
> ```
>/save patches
>Patches V1 and V2 
>[PatchV1](btnnote:patchV1)
>[PatchV2](btnnote:patchV2)
>```
> Voila! It's that simple to create button note 🙂

## . URL Button
Ah as you guessed! This method is used to add a URL button to your note. With this, you can redirect users to your website or even redirecting them to any channel, chat, or message!

You can add the URL button by adding the following syntax to your note

`[Button Name](btnurl:https://your.link.here)`

> **Example**
> Here we gonna add note `wiki` which will redirect users to Sophie's Wiki
>```
> /save wiki
> Click below button for help!
> [Wiki](btnurl:https://wiki.sophiebot.gq)
>```
> Simple!