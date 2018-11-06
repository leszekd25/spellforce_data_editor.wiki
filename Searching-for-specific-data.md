**Searching for specific data**

SpellforceDataEditor allows user to query game data using search panel below element list. 

**Search panel elements**

**Value**: Enter value you want to search for.

**Value type**: There are 3 value types: Numeric, Text, and Bitfield. Numeric only looks for elements which contain at least one numeric value equal to **Value**. Text only looks for elements that possess a text value which contains **Value** in its entirety; it also looks at element names on the list. Bitfield only looks for elements which contain at least one numeric value for which result of bitwise AND is equal to **Value** (value & **Value** = **Value**).

**Search by column**: When checked, only values from selected column are looked at to determine match. For Text value type, element names will not be looked at.

**New search**: Looks at every element in the category and lists matching elements in element list.

**Continue search**: Looks at elements in element list and filters the list based on search settings.

**Clear search**: Clears search results and lists every category element in element list.