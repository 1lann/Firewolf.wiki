## Client API functions
You can use these functions on Lua pages.


`firewolf.version` - Returns the Firewolf Browser's version as a string

`firewolf.redirect(url)` - Redirects the browser to another url, For example: `firewolf.redirect("mysite.com/page")`

`firewolf.download(url)` - Downloads a file to the /downloads folder from the server.
<br>Returns: _boolean_ success, _string_ file path/error message. See example below.

## Examples
`firewolf.download(url)`:
```lua
local success, msg = firewolf.download("mysite.com/myprogram")
if success then
    print("File downloaded to: " .. msg)
else
    print("Error while downloading file: " .. msg)
end
```