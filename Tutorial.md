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
1. For roles it is simple: **_once you have made the role make it mentionable_,** type anywhere on the server "\@[Role name here]" replacing the part in [] with the role, don't include the [] or "" either, eg. \@Muted and only copy the numbers.
2. Channels, right click on channels and copy id.
3. Servers, right click on the servers and copy id.
4. Owner, right click on your profile and click copy id.
