Extra methods that do not necessarily serve much purpose but are a nice QOL for those who would like to use it

## `string.loadingBar(percentage, width, fill, empty)`
Creates a simple loading bar string based on a percentage (represented in decimal, eg: 0.5 (50%) 0.7 (70%)) within a specific width
```lua
string.loadingBar(0.4, 10) --> "[####      ]" (I don't have the \127 character so its a # here)
string.loadingBar(0.7, 10, "@", "0") --> "[@@@@@@@000]"
```
**Parameters**
1. `percentage`: A `number` between 0-1 representing the percent completed
2. `width`: A `number` designating the length of the loading bar
3. `fill`?: A `string` to represent the filled in part of the bar --> defaults to "\127"
4. `empty?: A `string` to represent the unfilled part of the bar --> defaults to " "

**Returns**
1. `string`: The loading bar string