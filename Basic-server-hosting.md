# Basic server hosting

## Downloading
Servers can be hosted on both Normal and Advanced Computers only. You can download the server software either through accessing `rdnt://server` on a Firewolf client, or by downloading the server with the pastebin link http://pastebin.com/hi4xFVxn

## Running
The server can be started by running the program along with 1 argument, being the domain you would like the server to run on. Note: that after the first time you run the server software, you can run it without arguments and it will automatically launch it with the last domain used.

Example:
`fwserver mysite.com`

## The server console
>! Once you run the server, you will be greeted by the console where information is displayed, and you can type commands for the server to perform.
Command documentation:
- `rednet <on or off>` - Allows or disallows rednet connections to the server, instead of direct connections. When rednet connections are allowed, it allows more people over a distance and in a network of repeaters to access your site. When rednet connections are disallowed, it can increase security but decreases the coverage of people able to access the site. Default: on.
- `repeat <on or off>` - Whether for the server to repeat rednet messages. Turning this on allows more coverage to access other sites, however a high amount of servers which are repeating in an area with multiple repeaters can cause lag and slowdowns in the network. Therefore by default, this is turned off as of Firewolf 3.3. Default: off. 

... TBC