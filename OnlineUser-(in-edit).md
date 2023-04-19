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
When the player doesn't choose a bank menu the callback isn't called. 
Should the user only have one bank account he is permissioned to take money from the callback is called with the account.


# Fraction-service
## Fraction a player is in
In order to receive the fraction a user is in `FractionService getFractionService();` is used.
If the player is not in a fraction NONE will be returned. The player needs to be in Fraction-service or NONE will be returned.

## Joining the fraction-service
In order to go into fraction-service 'void enterFractionService(FractionService service);' is used. The service parameter is the fraction a player is supposed to join. 
List of possible fractions:
**_ENTER LIST HERE_**


## leaving the fraction-service

When a player should leave the fraction-service the void `leaveFractionService();` method is used.

# Team-ranks

## Check for team-member in service

To verify if a player is a team member who is in team-service `boolean isTeamler();` is used. `boolean isTeamPlus();` is to receive if the player has the team-member-plus rank.  The boolean is true if the player is in team-service / teamPlus-service.
## Check for the rank

The team-rank of a team member (team-service ignored) can be received by using `TeamRank getTeamRank();`.

When a team-member got a custom Rank `String getCustomTeamRankName();` can be used to receive the name of the custom rank. If the player doesn't have a special rank the normal rank is returned.

In order to check if the player is in a list of team-ranks `boolean hasTeamRank(@NonNull TeamRank... ranks);` is used.


## General-key

A general-key is used for the vehicle system. It grants access to every vehicle.
In order to check if the user has the permission to use a general-key `boolean isAllowedToUseGeneralKey();` can be used.
To check if the user is currently trying to use a general-key by holding the key in his hand `boolean isUsingGeneralKey();`is used. 
When the user doesn't have permission to use a general-key, the key is removed from his inventory.

## Team- and Supportservice

### Teamservice
The Teamservice is used to clearly communicate to players who are currently active on the server as a team-member.
A user can enter the team or support service when he has the permission. When the user doesn't have the permission required nothing happens.
`void joinTeamService();` is used to let the user join the Team Service.
To leave the team service again `void leaveTeamService();` is used.

### Supportservice
The Supportservice is used to show which team-members are currently helping other players.
To receive if a user is allowed to enter Supportservice `boolean canEnterSupportService();` is used. This doesn't set the user in Supportservice.
For that void `joinSupportService();` is used. To exit it again `void leaveSupportService();` is used.
To check if a user is in Supportservice `boolean isInSupportService();` can be used.
If an user doesn't have the required permission nothing will happen.

## Healing and reviving
When a users health reaches zero he is put into a mode where he is unable to move. The `void heal();` command will **not** revive him. The heal method only regenerates his health. To revive him the `void revive();` method is used.

## Moderating user
In order to moderate user many things are important. This includes idle time and block breaking/placing
### Idle
When a user doesn't perform any action on the server his idle time is being measured. After some time he is put into a idle-mode. The interactions with the user are then restricted for other players. To receive weither a user is in idle-mode `boolean isIdle();` is used.

### Vanish

Team members can enter a vanish state which **doesn't ** affect his visibility. He will be hidden however from things like the tab-list.
A Team member can be put into the vanish state by using the `void setVanish(boolean vanish);` method. This can either be true or false.
To check if someone is in vanish `boolean isVanish();` is used.

### Prison

**INFORMATION NEEDED WHETHER THIS IS A PUNISHMENT ON SERVER SIDE OR ARREST OF THE POLICE **
 /**
     * Imprisons this user.
     *
     * @param duration duration in minutes
     */
    void imprison(int duration);

    /**
     * Releases this user from prison (im imprisoned).
     */
    void releaseFromPrison();

### Check for registration on network
**INFORMATION REQUIERED WHETHER THIS IS ONLY FOR BETA-TESTING OR A NORMAL PROCEDURE**

### Blockplacement 
To prevent the destruction of the map a build protection is in place. Since users are going to use the region system to build their own houses a way to build on the region the have permission to. This can be done by using `boolean isAllowedToUse(Block block);`. This includes placing, breaking and using.

### Signs
A sign can either be changed or be cleared.
To change a sign the `  void changeSign(Block block, final String line1, final String line2, final String line3, final String line4);` Method is used. Every line can contain a maximum of 15 characters (Minecraft Standard).
To clear a sign void `resetSign(Block block);` is used. This will remove any content from the sign and set it into its default state.

### Navigation
To help user navigate on the server a Navigation System is used. To set the navigation ` void setNavigationTarget(Location location);` is used.
To reset the navigation `void resetNavigationTarget();` is used.












