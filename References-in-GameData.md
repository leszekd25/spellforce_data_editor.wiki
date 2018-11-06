**References in GameData**

Most GameData elements contain references to other elements (for example, elements from category 1. reference elements from category 2.) To keep track of references, SpellforceDataEditor provides with two ways of managing references.

**Orange fields**

Element display panel contains fields through which user modifies GameData. If the field is painted orange, the value contains a reference to another GameData element. Right-clicking orange field will quickly move you to the element referenced by it.

**Reference list**

Selecting Special forms -> Find all references... (or pressing F3) will bring you a list of all elements which reference currently displayed element. Selecting an element from that list will quickly move you to that element.

**Going back to previous element**

Upon moving to a referenced element, an orange "Back" button will appear. Clicking it will bring you to the previously displayed element.