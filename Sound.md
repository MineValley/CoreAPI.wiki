# Sound & Ambient

## Sound

A Sound can be played for a player by using `void playSound()` The first parameter is always the sound. This can either be a string with the correct sound name or an Sound object.
Aditionally a location can be defined where the sound is played by using a Location object. When a Location is defined a boolean value is needed to define if the sound is spatial.

Example:

`void playSound(String sound, Location location, boolean spatial);`

`void playSound(Sound sound);`

## Ambient

The current ambient a user is hearing can be obtained by using `AmbientSound getAmbient();` .

The ambient sound can be set using a AmbientSound object. `void setAmbient(AmbientSound ambient);` 
