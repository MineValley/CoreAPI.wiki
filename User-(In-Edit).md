# Online Status
To receive the online user object, you can use the `getOnlineUser()` method. This will give you the _OnlineUser_ object that contains information about the user.

If you need to reload the user object , you can use the `refresh()` method. This will update the object.

To check if a user is online, you can use the `isOnline(`) method. This will return a boolean whether this user is currently online.

If you need to obtain the UUID for a user, you can use the `getUniqueId()` method. This returns a string containing the UUID.

To get the name of a user, you can use the `getName()` method. This returns a string containing the user's name.
# Telephone

The Telephone of an user can be received by using Telephone `getTelephone();` method.

# Friends & Marriage
## Friends
If you want to obtain all the friends of an user, you can use the `getTelephone()` method. This returns a user list (List<user>) that contains the list of friends.

To add a friend to an users list you can use the method `addFriend(User user)`. This adds the user to the friend list. This also adds the other user to the other users list.

If you want to remove a friend< you can use `removeFriend(User user)`. This removes the user of the friend list. 

## Mariage 
