- `firewolf.version` - Returns the Firewolf Browser's version as a string
- `firewolf.redirect(url)` - Redirects the browser to another url, Ex: `firewolf.redirect("mysite.com/page")`
- `firewolf.download(url)` - Downloads a file to the /downloads folder from the server. Returns `success(bool), message(file path on success, error message on failure)` Ex:
```lua
local success, msg = firewolf.download("mysite.com/myprogram")
if success then
    print("File downloaded to: " .. msg)
else
    print("Error while downloading file: " .. msg)
end
```