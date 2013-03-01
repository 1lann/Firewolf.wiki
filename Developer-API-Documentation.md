This is the complete documentation of all the API functions available to website developers. Message me (GravityScore) on the ComptuerCraft forums if you spot anything that is incorrect or needs adding.

# Contents

## Drawing
`centerPrint(string text)`

`cPrint(string text)`

`centerWrite(string text)`

`cWrite(string text)`

`leftPrint(string text)`

`lPrint(string text)`

`leftWrite(string text)`

`lWrite(string text)`

`rightPrint(string text)`

`rPrint(string text)`

`rightWrite(string text)`

`rWrite(string text)`

## User Input
`prompt(table list[, string direction])`

`scrollingPrompt(table list, integer x, integer y, integer length[, integer width])`

## Downloading
`urlDownload(string url)`

`pastebinDownload(string code)`

`loadImageFromServer(string imagePath)`

`loadFileFromServer(string filePath)`

`saveFileToUserComputer(string contents)`

`ioReadFileFromServer(string filePath)`

## Saving

`saveDataFile(string path, string contents)`

`readDataFile(string path)`

## Other
`redirect(string website)`

`themeColor(string tag)`

`showBar()`

`hideBar()`

# Documentation

## Drawing
`centerPrint(string text) OR cPrint(string text)`

Prints the string `text` to the center of the screen.
Returns nothing.


`centerWrite(string text) OR cWrite(string text)`

Writes the string `text` to the center of the screen.
Returns nothing.


`leftPrint(string text) OR lPrint(string text)`

Prints the string `text` to the left of the screen.
Returns nothing.


`leftWrite(string text) OR lWrite(string text)`

Writes the string `text` to the left of the screen.
Returns nothing.


`rightPrint(string text) OR rPrint(string text)`

Prints the string `text` to the right of the screen.
Returns nothing.


`rightWrite(string text) OR rWrite(string text)`

Writes the string `text` to the right of the screen.
Returns nothing.

## User Input

`prompt(table list[, string direction])`

Prompts the user to select an option from the table `list`
`list` must be formatted like: `{ { [1st option name], [1st option x location], [1st option y location] }, { [2nd option name], [2nd option x location], [2nd option y location] }, ... }`.
`list` example: `{ { "First Option", 1, 3 }, { "Second Option", 1, 5 }, { "Third Option", 1, 7 } }`.
`direction` must be either be `"vertical"` or `"horizontal"` (defaults to vertical), and is used when the user is using a normal computer (does not support mouse click). It tells the software which set of arrow keys to use to change the selected option (either the left/right keys, or the up/down).
Returns the name of the selected option.
Example usage: `local selectedOptionName = prompt({{"Option 1", 1, 3}, {"Option 2", 1, 5}}, "vertical")`


`scrollingPrompt(table list, integer x, integer y, integer length[, integer width])`

Prompts the user to select an option from a vertically arranged list of options that will scroll up or down.
`list` must be a table of strings to display.
`x` is the starting x location of the prompt.
`y` is the starting y location of the prompt.
`length` is the length in lines of how high the prompt should be.
`width` is the width of the prompt, and defaults to `term.getSize() - 3`.
Returns the name of the selected option.

## Downloading

`urlDownload(string url)`

Prompts the user to download a file from the URL `url`. 
`url` must begin with `http://`.
Returns the file path the user selected to store the file at, or nil if the download failed.


`pastebinDownload(string code)`

Prompts the user to download a file with the code `code` from Pastebin.
Returns the file path the user selected to store the file at, or nil if the download failed.


`loadImageFromServer(string imagePath)`

Downloads an image from your server. The image must be inside the server folder. The `imagePath` is the path to the image, starting in the server folder.
Returns the loaded image that is returned by `paintutils.loadImage(image)`. Returns nil if the download failed or if the image could not be found.


`loadFileFromServer(string filePath)`

Downloads a file from the server. The file must be inside the server folder. The `filePath` is the path to the file, starting in the server folder.
Returns the contents of the file. Returns nil if the download failed or if the file could not be found.


`saveFileToUserComputer(string contents)`

Saves a file with the contents of `contents` to the user's computer, by prompting them.
Returns the path the file was saved to, or nil if the file was chosen not to be saved.


`ioReadFileFromServer(string filePath)`

Downloads a file from your server. The file must be inside the server folder. The `filePath` is the path to the file, starting in the server folder.
Returns the file handle object that is returned by `io.open(file, mode)` in read mode. Returns nil if the download failed or if the file could not be found.

## Saving

`saveDataFile(string path, string contents)`

Temporarily saves a file to the computer in the Firewolf data folder, with the path `path`, and contents `contents`. Files saved here can be read using `readDataFile(string path)` below. Note all saved data files are removed when the website is exited, meaning they are not persistant across page loads.
Returns nil.


`readDataFile(string path)`

Returns the contents of a data file saved in the Firewolf data folder using the `saveDataFile` function above, or nil if the data file does not exist.
If the path to the data file is needed to be specified, all data files are stored in `/.Firewolf_Data/website_data`, and all slashes (/) in the path name are replaced with `$slazh$`.

## Other

`redirect(string website)`

Exits the currently running website and loads the website with the URL `website`.
Returns nothing.


`themeColor(string tag[, color default])` or `themeColour(string tag[, color default])`

Returns the color in the current theme with the tag `tag`, or if the tag could not be found, it returns the optional color `default`, or if `default` is nil, then it returns white.
`tag` is the tag name of a color in a Firewolf theme file, such as `background`, `top-box`, `bottom-box`, etc.
For a full list, view the [Making a Theme](https://github.com/1lann/Firewolf/wiki/Making-a-Theme) tutorial.

`showBar()`

Shows the address bar if it is hiding.

`hideBar()`

Hides the top address bar. Can be shown again by calling `showBar()`