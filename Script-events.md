## Script events

Here is a list of all available events in the editor. Unless noted otherwise, these are placed in the root control of a State type script.

## Events category

**OnEvent**: General type event. Any other event can somehow be derived from it, though it is simpler to just use those instead. If **RemoveTransition** is set to True, the event will only trigger once.

**OnIdleGoHome**: A useful event which allows NPC to return to its home point after it is finished engaging enemy or otherwise doing some job. X and Y specify its home point, Direction specifies its direction upon reaching its home.

tbd...