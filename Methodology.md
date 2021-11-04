# Methods for Creating the Game
## Dialogue System
In a dialogue system, the characters need to be able to:
- Remember what they have already said to the character.
- Talk about things dependent on events that have already happened.
- Communicate with each other.

The preferable way to do all of this is through one/multiple JSON files.

The first consideration is that characters will need to talk about things by checking to see if other events have already happened. This could be done with bools being set from false to true after an event has happened, but this would lead to a lot of variables. Another way this could be done is by having "scenes", where characters would have dialogue related to each scene. The problem with this, though, is that the dialogue would have to be much more linear and less dynamic, because if the dialogue is set for the scene, there's no way for the character to change their words depending on other things that have happened.

The optimal situation would be to have a JSON file or multiple JSON files where anyone could edit or put in new dialogue text.