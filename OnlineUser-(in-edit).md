# Receive player-object of user in reference

`Player getPlayer();`   
is used to recive the information of the player provided by the MineValley server.

`User getUser();`
is used to recive the user data from Minecraft.

`void closeInventory();`
is used to prevent a bug when a player joins.

## Client information
`boolean isUsingLabyMod();` Returns a boolean value if the selected user is using LabyMod. The boolean won't be set immediateley. A delay is needed. 

`McVersion getVersion();` Returns the current version of the client of a user. 





# Sound & Ambient

## Sound

A Sound can be played for a player by using `void playSound()` The first parameter is always the sound. This can either be a string with the correct sound name or an Sound object.
Aditionally a location can be defined where the sound is played by using a 'Location' object. When a Location is defined a boolean value is needed to define if the sound is spatial.

Example:

`void playSound(String sound, Location location, boolean spatial);`

`void playSound(Sound sound);`

## Ambient

The current ambient a user is hearing can be obtained by using `AmbientSound getAmbient();` .

# Credits
The credits of the developers can be sent using `void sendCredits();`



# Messages
The sendMessage method is used to send messages to a user. The API has several overloaded methods that allow the user to send messages with different options, such as a prefix, a notice, or a chat menu.

## Actionbar message

A message in the actionbar can be sent using `void sendActionBar(@NonNull String message)`

## Message without BaseComponent[]
The first method, `void sendMessage(@NonNull String message)`, sends a message to the user without any prefix or color, using the default `player.sendMessage()` method.

The second method, `void sendMessage(@NonNull String message, @NonNull Notice notice)`, sends a message to the user with a notice that the user can click to get more information about the message.

The third method, `void sendMessage(@NonNull MessageType messageType, @NonNull String message)`, sends a message to the user with a specific prefix, defined by the messageType parameter.

The fourth method, `void sendMessage(@NonNull MessageType messageType, @NonNull String message, @NonNull Notice notice)`, sends a message to the user with a specific prefix and a notice that the user can click to get more information about the message.

## Message with BaseComponent[]
For more information about creating a message using BaseComponen please click [here](https://www.spigotmc.org/wiki/the-chat-component-api/).

The first method, `void sendMessage(@NonNull MessageType messageType, @NonNull BaseComponent[] baseComponent)`, sends a message to the user with a specific prefix, using ComponentBuilders.

The second method, `void sendMessage(@NonNull MessageType messageType, @NonNull BaseComponent[] baseComponent, @NonNull Notice notice)`, sends a message to the user with a specific prefix, using ComponentBuilders, and with a notice that the user can click to get more information about the message.

The third method, `void sendMessage(@NonNull BaseComponent[] baseComponent)`, sends a message to the user, using ComponentBuilders, allowing the use of hover and click-events.

The fourth method, `void sendMessage(@NonNull BaseComponent[] baseComponent, @NonNull Notice notice)`, sends a message to the user, using ComponentBuilders, allowing the use of hover and click-events, with a notice that the user can click to get more information about the message.


## Message with clickable options

If you want to create a message with the ability to let the player choose an option you need to use 'ChatMenu'.
The chatmenu option is used before a notice and after the ComponentBuilder or String.
When creating a chatmenu options can be added using `void addOption(Option option);`
An 'Option' contains a String and a 'ClickableMessage' for more information please refer to the Option documentation.

## Error message

`void sendError()` sends the "Unbekannter Befehl!" message to the player.

# Chat-interface
## Input

If you want the user to perform an input the `void input(@NonNull String message, @NonNull Consumer<String> callback)` method is needed. 
The message contains the question or request sent to the user. The callback is the String that will be returned with the input of the user. 

## Interface control

To check if the user is in a Interface the `boolean isInChatInterface()` method is used. The return value is a boolean datatype.

If you want to stop the input you have to use `void leaveInterface();`  


# Bank

If there is a need to receive a user input for choosing a bank account `void askForBankAccount(Consumer<BankAccount> callback)` is needed to be used.
When the user doesn't choose a bank menu the callback isn't called. 
Should the user only have one bank account he is permissioned to take money from the callback is called with the account.


# Fraction

In order to receive the fraction a user is in `FractionService getFractionService();` is used.
If the user is not in a fraction NONE will be returned.

## leaving a fraction


If a player 


