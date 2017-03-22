First, *this is the Windows Install Guide*. You can try to apply it to whatever OS you'd like, but the only one it is meant for is Windows. Specifically, this guide has Windows 10 x64 in mind, but it is very likely to work for Windows 7+. To see other guides, [click here](../home).

Great, now that that's out of the way, let's get started. Here is what you're going to need to run this bot for yourself.

## 1. What you'll need

- [Discord](https://discordapp.com/download). (Duh.)
- [Node.js](https://nodejs.org/en/download/). Not sure what the minimum version requirement is, but 7.7.1+ should work well.
- [CoolBot Code](https://github.com/hingobway/coolbot/archive/stable.zip). This is a zip, you'll have to extract it into a new folder.

## 2. Setting up Node
Just to make this job even harder for you, we haven't included the node packages required for this project into the repository. That means you have to configure it all by yourself. (Just kidding, I'm helping you.)

### 2a. Initializing Node
Inside the folder housing the CoolBot commands, Shift+Right-click and click "Open command window here."

First, type the following command:

    npm init
It is now going to prompt you for a lot of things that don't matter in the slightest. (Unless you already know what this is, you're probably capable of doing this without help.) 

Basically, just press enter a bunch of times (probably ~10) until you get another prompt for a command. (No, you don't have to type yes at the end if you don't want to, just power your entering right through that as well.)

### 2b. Installing the Packages
This part really isn't very hard. All you have to do is go line by line, typing these commands, waiting for the package to install, then moving on to the next one. It can take some time, however.

> **QUICK TIP:**  You very well may get warning messages throughout the installations. As long as they aren't hard errors, it's okay, and to be expected.

Ok, here goes:

    npm install --save discord.js
    npm install --save discord.js-commando
    npm install ini
