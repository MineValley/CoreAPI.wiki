

Messages can be send to an user with or without a prefix. Every message is send via the `void sendMessage()`. Every parameter is not nullable (`@NonNull`)
A 'Notice' provides additional information for the user when he clicks on the text.
## Standard message with prefix
Every message without a chatmenu starts with the 'MessageType' object. After declaring the messagetype a String is needed with the 





## Standard message without prefix
Every message without a prefix starts with a string that contains the contents of the message. After the string a Notice can be added using a 'Notice' object.
These are the two viable executions of a message without prefix:

`void sendMessage(@NonNull String message);`

`void sendMessage(@NonNull String message, @NonNull Notice notice);`

