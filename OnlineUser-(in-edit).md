# Receive player-object of user in reference

`Player getPlayer();`   
**NOTE FOR FINAL EDIT: What is the difference**

`User getUser();`

`void closeInventory();`     **NOTE FOIT: Is this needed/ why is it here?**

## Client information
`boolean isUsingLabyMod();` Returns a boolean value if the selected user is using LabyMod. The boolean won't be set immediateley. A delay is needed. 

`McVersion getVersion();` Returns the current version of the client of a user. 





# Sound & Ambient

## Sound

A Sound can be played for a player by using `void playSound()` The first parameter is always the sound. This can either be a string with the correct sound name or an Sound object.
Aditionally a location can be defined where the sound is played by using a Location object. When a Location is defined a boolean value is needed to define if the sound is spatial.

Example:

`void playSound(String sound, Location location, boolean spatial);`

`void playSound(Sound sound);`

## Ambient

The current ambient a user is hearing can be obtained by using `AmbientSound getAmbient();` .





# Messages


Messages can be send to an user with or without a prefix. Every message is send via the `void sendMessage()`. Every parameter is not nullable (`@NonNull`)
A 'Notice' provides additional information for the user when he clicks on the text.
## Standard message with prefix
Every message without a chatmenu starts with the 'MessageType' object. After declaring the messagetype a string is needed which contains the message.
A notice can be added.

## Sending a message using the BaseComponent API

When creating a message with the BaseComponent API an object 'BaseComponent[]' is needed. For more information about creating a message using BaseComponent please click [here](https://www.spigotmc.org/wiki/the-chat-component-api/) or [here](https://ci.md-5.net/job/BungeeCord/ws/chat/target/apidocs/deprecated-list.html) (The second website isn't working correctly)
A notice can be added here once again.
A messagetype is **NOT** required but can be used.
Example:

`void sendMessage(@NonNull MessageType messageType, @NonNull BaseComponent[] baseComponent);`

`void sendMessage(@NonNull BaseComponent[] baseComponent, @NonNull Notice notice);`



## Standard message without prefix
Every message without a prefix starts with a string that contains the contents of the message. After the string a Notice 
can be added using a 'Notice' object.
These are the two viable executions of a message without prefix:

`void sendMessage(@NonNull String message);`

`void sendMessage(@NonNull String message, Notice notice);`

## Message with clickable options

If you want to create a message with the ability to let the player choose an option you need to use 'ChatMenu'.
The chatmenu option is used before a notice and after the ComponentBuilder or String.
When creating a chatmenu options can be added using `void addOption(Option option);`
An 'Option' contains a String and a 'ClickableMessage' for more information please refer to the Option documentation.



