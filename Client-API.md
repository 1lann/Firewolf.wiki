## Client API functions
You can use these functions on Lua pages.


`firewolf.version` - Returns the Firewolf Browser's version as a string.

`center(text)` - Center writes text.

`firewolf.redirect(url)` - Redirects the browser to another url, For example: `firewolf.redirect("mysite.com/page")`

`firewolf.download(url)` - Downloads a file to the /downloads folder from the server.
<br>Returns: _boolean_ success, _string_ file path/error message. See example below.

`firewolf.loadImage(url)` - Loads an image as returned by `paintutils.loadImage(path)` from the server.
<br>Returns: _image_ image, _string_ error message. See example below.

`firewolf.query(url, [vars])` - Sends a request/query/data to the server and returns the text sent back from the server, recommended to be used in conjunction with the [Server API](Server-API) to make things like forms and logins. `vars` is a table to be sent along with the url request, more information below.
<br>Returns: _string_ string the server responded with, otherwise false if error. See example below.

## Examples
`firewolf.download(url):`
```lua
local success, msg = firewolf.download("mysite.com/myprogram")
-- This would be hosted on the server directory as 
-- /fw_servers/mysite.com/myprogram
if success then
    print("File downloaded to: " .. msg)
else
    print("Error while downloading file: " .. msg)
end
```
<br>
`firewolf.loadImage(url):`
```lua
local image, error = firewolf.loadImage("mysite.com/image")
if image then
    -- Draws the image in the top left corner
    paintutils.drawImage(image, 1, 1)
else
    print("Could not load image: " .. error)
end
```
<br>
`firewolf.query(url, [vars]):`

Vars should be a dictionary array, like: `{["cat"] = "meow", ["dog"] = "woof"}`. All objects in the array should be strings, else they would be converted to strings. The [Server API](Server-API) will be able to receive this dictionary array as a parameter to the handler function.
```lua
vars = {["cat"] = "meow", ["dog"] = "woof"}
local resp = firewolf.query("mysite.com/query", vars)
if resp then
    print("Server responded with: " .. resp)
else
    print("Error when querying server!")
end
```
Notices with firewolf.query:
<br>The vars in the query are just like POST appended urls you see in PHP. So if I were to use the dictionary example above, what is really happening is that it's sending to the server: `mysite.com/query?cat=meow&dog=woof`. The contents are automatically encoded, and the Server API automatically turns it back into a dictionary array. This is just a reference for people wanting to do something special/making their own server software.
