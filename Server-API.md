## Introduction
The Server API allows you to interact and send messages between the client and the server, allowing you to do all sorts of things from forms, login prompts, chatrooms. The possibilities are endless! The Server and Client API both take advantage of Firewolf's fast and encrypted networking system.

## Queries
Queries is the core of sending data from the client to the server, think of it like AJAX for Firewolf. Queries work like appending variables to the URLs, just like what you see in PHP. Example: `mysite.com/query?cat=meow&dog=woof` The Server API automatically decodes the variables on the handler call (See below). These queries bring unlimited possibilities for what you can do between the client and server.

## Setup
To use the Server API, first create a file in your server domain directory named "server_api", inside there you stick your functions and code for the Server API, that's it!

## Functions
`server.domain` - Returns the server's domain. Ex: `print(server.domain) -- mysite.com

`server.log(text)` - Logs the text to the server console

`server.handleRequest(page, func)` - Runs the function provided when matching pages are requested. See below for more information.

`server.applyTemplate(vars, template)` - Applies "vars" to the file path of a template file

## Handling Requests
`server.handleRequest(page, func)`

### page
"page" is a string that specifies the the pages requested to run the function func. The page must be the page right after the domain root.
<br>Examples:
```lua
server.handleRequest("cat", myFunction)
```
Will match:
```
mysite.com/cat
mysite.com/cat/meow/dog/
mysite.com/cat?dog=woof
mysite.com/cat/meow?dog=woof
```
<br>
```lua
server.handleRequest("/", myFunction)
```
Will match every request
<br><br>
```lua
server.handleRequest("not-found", myFunction)
```
Will match every "page not found" request
<br>
<br>
If you need to filter the results, you can make your function filter it out. Firewolf server will only respond with content if your function returns anything. See the next section for more information.

### func
Firewolf server will run the function provided with 2 arguments, the raw page request, and the query variables in a dictionary table, if any. If the function returns anything, the request will be overridden from what would have happened if there was no server_api, and would respond with the data the function returned. If the function returns nil, Firewolf server will continue and respond with whatever it would normally respond with.

You can also change the header of the response by returning a second variable. At this moment, the header can only be changed to "fwml"

Examples:
```lua
local myFunction = function(page, vars)
    -- If you need to remove the query stuff from the page requested
    pageWithoutQuery = page:match("^[^%?]+") 
    ...
    return "print('hello')"
    or
    return "[br]hello", "fwml"
    or
    return nil -- Not gonna do an API response
end

server.handleRequest("cat", myFunction)
````

A request of `mysite.com/cat` will call `myFunction("cat", nil)`<br>
A request of `mysite.com/cat?dog=woof` will call `myFunction("cat?dog=woof", {["dog"]="woof"})`<br>
A request of `mysite.com/cat/meow?dog=woof` will call `myFunction("cat/meow?dog=woof", {["dog"]="woof"})`<br>

## Examples