Not fully in depth, or fancy, but here:
### I Required on server for config.json:
1. 2 Servers, one main and one as a "staff server", rjb for main, staff_server for staff server
2. Channels on main, 1) General (general) 2) Announcements (announcements) 3) Subreddit_news_channel 4) giveaways_channel 5) request_channel 6) bot commands (b_commands) 7) genius backroom (g_backroom) 8) developer backroom (dev_backroom) 9) admin 10) public_mod_logs 11) server_logs 12) report_logs
3. Channels on staff server(?), 1) staff_server_logs 2) staff_mod_logs 3) staff_report_logs 4) pics_logging_channel (why is this even a thing, also this maybe is actually in the main server?)
4. Roles, everything else I did not mention are the roles, make them what ever name you want, will show how to fill in later.
Note: No clue what the compatibility_emoji is, but according to the files, it might be related to the staff server
### II Required for bot for config.json:
1. Token, assuming you know how to make a bot this should be self explanatory.
2. google_api_key, [Here](https://console.developers.google.com) get to the api section, create a new project, use the YouTube Data API v3, create credentials, use on cli, copy key.
3. Owner, that is you.
### III Filling in the blanks:
1. For roles it is simple: **_once you have made the role make it mentionable_,** type anywhere on the server "(Backslash)@[Role name here]" replacing the part in [ ] with the role, don't include the [ ] or "" either, eg. [this](https://imgur.com/a/kLgmqUI) and only copy the numbers.
2. Channels, right click on channels and copy id.
3. Servers, right click on the servers and copy id.
4. Owner, right click on your profile and click copy id.
### IV Setting up the bot:
Note: this section gets a bit tricky depending on your OS, but it is still very similar between each.
1. Requirements: Nodejs, npm comes with it, I recommend the latest version, some console, maybe python, and I believe that is all for now.
2. Install needed packages by going to the folder and running npm install (ignore peer dependencies for now).
3. For the peer dependencies, you should only have to get node-opus@0.2.7 (0.2.7 is the version, it is recommended).
**Note: Do not get opusscript as it is not recommended and it _might_ conflict with node-opus.**
4. Try to run the bot using "node index.js" without the "", if you get an error it is most likely not installed dependencies, so if it tells you say "dependencies not found" use npm and install them that way.
**Note: sqlite3 does not premade binaries for the raspberrypi, so to install it use npm install sqlite3@2.0.0 --build-from-source**
5. In order for you to play music, you must make sure you have installed BOTH fluent-ffmpeg and ffmpeg from using npm install, if one isn't installed, it won't work.
### That should be all, but if you are having issues, I (DeSunDo#8398 discord) may be able to help, but you should probably ask the creator alexdominat for help, as he created the bot.