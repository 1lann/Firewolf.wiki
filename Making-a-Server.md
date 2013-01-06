This is an introduction on how to create your first server, and a simple explanation of the server software. You can message me (GravityScore) on the ComputerCraft forums if you have any questions, need anything clarified, or noticed any derps in this page :P

## Introduction

Websites in Firewolf are basically a collection of Lua scripts which act as pages of the website. The Lua scripts tell the Firewolf client what to do when you load the webpage. You are able to make your own websites in Firewolf, and edit multiple pages for each - as well as redirect and communicate between pages using the Firewolf Server API.

## The Server Software

Websites are hosted using the Firewolf server software, which responds to requests by Firewolf clients from across the Minecraft world. They respond to 2 types of requests - search requests and site requests. Site requests are when someone using a Firewolf client wants to load a webpage, the webpage name is broadcasted across the world, and a server will respond with the contents of the requested page. A search request is when the message `rednet.api.ping.searchengine` is broadcasted. All Firewolf servers respond with the name of their websites.

## Creating Your First Site

Websites are able to be created, managed and edited from the built-in Firewolf site `rdnt://server`. On the left of this page is a list of all Firewolf servers that exist on the computer you are using. On the right are actions you can perform on a selected server. To create a new server, click the `[- New Server -]` button on the left.

A new screen will pop up and ask you for the site's name, and then for the sites URL. The URL is the address of the website - the one the user can type into the address bar to visit your site. The URL is not allowed to have any of the following characters included in it (Firewolf will warn you if you do include any of these): `{"/", "| |", " ", "@", "!", "$", "#", "%", "^", "&", "*", "(", ")", "[", "]", "{", "}", "\\", "\"", "'", ":", ";", "?", "<", ">", ",", "`", "-"}`. Choose your site name wisely - you're not able to change it later on.

## Hosting Your Site

Once you have created your site, you'll see it has appeared in the list of websites in `rdnt://server`! You can create as many sites as you want on 1 computer - but you'll only be able to host 1 at a time. To start hosting your site, click the `[- Start -]` button on the right panel. This will launch the server software and allow your site to be visible in other people's Firewolf clients. 

To see your site currently, go to a different computer than the one that is hosting the site, run Firewolf, and open the address bar. Type in nothing, hit enter and you'll see all of the sites that exist in your Minecraft world. Your site should appear here, and you should be able to click on it and visit it! Currently, your site will only show a simple "Welcome to My Site!" message, but we can change that!

## Editing Your Site

Return to the computer that is hosting your site and click the button that says `[- Edit -]` at the top of the server software. The screen should disappear and be replaced by something that looks very similar to CraftOS (the shell). From here, you will be able to create, edit, delete, update, move, rename, etc... all of your site's pages.

Type `ls`. This will list all of the pages in your site. You should see 2 results - the `home` page and the `serverAPI` page. I'll explain the `serverAPI` page later. The `home` page is the default page Firewolf will load when someone visits your site in their Firewolf client. 

Type `edit home`. This will open up the edit program and you'll be able to edit the homepage of your site. All webpages in Firewolf are basic Lua scripts, and work the same way as any programs that you would program out of Firewolf. You can use the ComputerCraft `term` API to print and write things to the screen, the `paintutils` API to load images, and any other built-in APIs to help you write your site. 

## The Firewolf Developer's API

In addition to all of the built-in APIs available to you, there is the Firewolf Developer's API, which is a collection of useful functions available to you by default in Firewolf webpages. An example of one is found on the second line of the default home page. `centerPrint` is a function that's in the Firewolf Developer's API, and it simply prints some text to the center of the screen.

You can find the full documentation on the Firewolf Developer's API [here](https://github.com/1lann/Firewolf/wiki/Developer-API-Documentation).

## Creating More Pages

Your website can have more than the default `home` page. If you return to the shell-like page editor of the server software (by exiting the edit program), you are able to use functions like `pastebin get ...`, `move /test my_test_page`, `rename my_test_page my_epic_new_test_page`, etc... You can also create empty pages with just `edit my_new_page`. This will open the edit program, and you can start typing instantly!

## Example Website

Here is an example script for a homepage of a site:

```term.setBackgroundColor(colors.gray)
term.setTextColor(colors.red)
term.clear()
term.setCursorPos(1, 1)
print("")
centerPrint("Welcome to My Epic Website!")
print("\n")
term.setCursorPos(3, 5)
write("What can I help you with?")
local opt = prompt({{"Suggestion for this page", 5, 6}, {"I want to know how epic this page is!", 5, 8}})
if opt == "Suggestion for this page" then
  term.setCursorPos(5, 6)
  term.clearLine()
  write("Sorry, this page is too awesome for")
  term.setCursorPos(5, 7)
  write("suggestions!")
elseif opt == "I want to know how epic this page is!" then
  term.setCursorPos(5, 8)
  term.clearLine()
  write("It is very epic. Beyond your")
  term.setCursorPos(5, 9)
  write("comprehension!")
end```