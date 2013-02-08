# The RDNT 2.0 Protocol

The main sending and receiving protocol in place in Firewolf at the moment is the RDNT 2.0 protocol. This is an improvement on RDNT 1.0, originally developed by ComputerCraftFan11 for his Rednet Explorer, and was in use in Firewolf up until version 2.3.8.

The RDNT protocol dictates the way Firewolf sends and receives search and website data. It is separated into 2 main parts: search and get. The search part dictates how Firewolf lists all of the websites available within Rednet modem range, and the get part dictates how Firewolf downloads the website's source code from the hosting computer.

## Search

Search works by first broadcasting "firewolf.broadcast.dns.list" to all computers in modem range (using rednet.broadcast). Each running server then responds with something like "firewolf-site:www.test.com", where "www.test.com" is the URL of the site. The receiving client then parses this message, and stores all site URLs and corresponding website IDs into an array. The website IDs are required for downloading from a host.

Note the getSearchResults function in Firewolf is fairly complicated due to several features. A simple example could be something like: 

```
local sites = {}
rednet.broadcast("firewolf.broadcast.dns.list")
while true do
  local sid, msg = rednet.receive(0.05)
  if sid and msg:sub(1, 14) == "firewolf-site:" then
    local surl = msg:sub(15, -1)
    table.insert(sites, {id = id, url = surl})
  else
    break
  end
end
```

## Get

Get is the section of the RDNT 2.0 protocol which details how clients download from server hosts. When a client requests a URL with an optional page name after it (written like a normal URL - "www.test.com/test"), a message is sent to the ID of the requested URL (stored from the search results). The client then should send a message (using rednet.send) to the ID containing the site's URL (eg. "www.test.com" or "www.test.com/test"). The server software will then respond with the appropriate page, found by:
1. If the sent URL does not contain a specified page, then the home page is sent back to the requesting ID (eg. if "www.test.com" or "www.test.com/" or "www.test.com/home" was sent)
2. If the sent URL does contain a specified page, the beginning address is removed to find the page name. If the corresponding page was found in the data folder, then it is sent back to the requesting ID.
3. A server will ignore the page serverapi (eg. "www.test.com/serverapi"), as the serverapi file is a reserved file for Firewolf, and can be used by developers to help them better program sites.

Example code of a simple get script:

```
rednet.send(siteid, siteurl)
local clock = os.clock()
while os.clock() - clock < 0.05 do
  local id, content = rednet.receive(0.05)
  if id and id == siteid then
    return content
  end
end
return nil
```

## Server

The server part of the RDNT 2.0 protocol works by checking whether the start of the url requested contains the server's server address, then responds accordingly. If the message is "firewolf.broadcast.dns.ping" then it responds with "firewolf-site:" followed by the server's website's URL.

Example:
```
website = "example.com"
while true do
  id, mes = rednet.receive()
  if mes:find("/") then
    local a = mes:sub(1, mes:find("/") - 1)
    if a == website then
      -- Process
    end
  elseif mes == "firewolf.broadcast.dns.list" then
    rednet.send(id, "firewolf-site:" .. website)
  end
end
```