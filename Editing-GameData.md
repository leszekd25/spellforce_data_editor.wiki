**Editing GameData**

GameData can be edited in the following ways: adding new elements, modifying existing elements, removing elements.

**Adding new elements**

Pressing "Insert" button will add a new element under the selected element. All element values will be set to 0 (or empty string, if it's a text value).

Pressing "Copy" button will copy selected element to memory, and will add yellow tint to the "Insert" button. Pressing "Insert" button while it's tinted yellow will paste a copied element under the selected element. Pressing "Clear" button will remove copied element from memory and will remove yellow tint from the "Insert" button.

**Important note**: Make sure to assign proper IDs to newly created elements. Most categories will not tolerate elements of which IDs are out of ascending order. Editor will not fix this for you.

**Modifying elements**

Element modification is done exclusively through element modification panel. You can use controls supplied for each category to modify elements from these categories. Values provided by the user are passed through basic input sanitization, but are otherwise not guaranteed to work in-game.

**Removing elements**

Pressing "Remove" button will remove selected element from GameData. No catch here.

**Undo and Redo**

Selecting Edit -> Undo (or pressing Ctrl+Z) will undo last action made by user: element addition, modification, or removal. Selecting Edit -> Redo (or pressing Ctrl+Y) will redo last action undone by using Undo. Using Undo multiple times will undo last mutiple actions made by user. Using Redo multiple times will redo last multiple undone actions. Making any action while there are undone actions will make the Undo on those actions permanent, effectively clearing Undo history: Redo will no longer work on those actions.

**Saving changes**

All GameData modification is done in memory. You must save the modified GameData using File -> Save as... (or pressing Ctrl+S) to make the changes permanent.