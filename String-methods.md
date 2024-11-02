All the functional string methods

### `string.count(to_count, count)`
Returns the amount of string in string, useful for counting characters
```lua
string.count("Hello there!", "l") --> 3
```
**Parameters**
1. `to_count`: The `string` to count from
2. `count`: The `string` to count in the first argument

**Returns**
1. The amount of `count` in `to_count`

### `string.fracture(string)`
Returns a table of all characters of a string
```lua
string.fracture("Hello") --> { "H" , "e" , "l" , "l" , "o" }
```
**Parameters**
1. `string`: The `string` to fracture into its singular characters

**Returns**
1. `table`: A `table` with all the individual characters in the string

### `string.wrap(string, max_width)`
Returns a table with a wrapped string within a determined size, useful for buttons with large text but small size
```lua
string.wrap("Hello",2) --> { "He", "ll", "o")
string.wrap("Hellooooooo", 3) --> { "Hel", "loo", "ooo", "oo" }
```

**Parameters**
1. `string`: The `string` to wrap
2. `max_width`: The maximum length `number` before the a new value is made

**Returns**
1. `table`: A table with all the sections of the string

### `string.centerX(string, width)`
Returns the X coordinate necessary to center a string to on a screen (floored)
```lua
string.centerX("Hellooo", 51) --> 22
-- Now I can use this to write something to the center of my screen
term.setCursorPos(22, 1)
write("Helloo") --> Nice and centered :]
```
**Parameters**
1. `string`: The `string` to center
2. `width`: The width `number` to put the string in the center of

**Returns**
1. `number`: The position to write the string to center it

### `string.split(string, seperator)`
Returns a table of a string separated by the seperator (non inclusive)
```lua
string.split("This is a cool test to show off!") --> {"This", "is", "a", "cool", "test", "to", "show", "off!"}
string.split("This is a cool test to show off!", "i") --> {"Th", "s ", "s a cool test to show off!"}
```
**Parameters**
1. `string`: The `string` to separate
2. `seperator`: The seperator `string` that will split the string into parts

**Returns**
1. `table`: A table with all the separated strings