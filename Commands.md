Hans has a variety of commands. All built with `SlashCommandBuilder` 

### 🛡 Moderation
#### `/moderation`
- **purge {n}** : Purge an `n` amount of messaged, max 100 and not older than 15 days (Discord API limit) 
- **sentiment** : Allows to enable/disable the plugin and send Hans's report to a specific channel.


### 🎲 Random & Fun
#### `/about`
Returns @user information


####  `/mock`
Moks a given text, converting it to the famous Sponge-Bob meme format.  

---
### 🧰 Utility
#### `/weather`
Returns the weather status based on a City

#### `/reddit`
- **subscribe**: `{subreddit}  {channel}`  Allows you to subscribe to a given r/subreddit and send the latest post to a specific channel id.
- **unsubscribe**: `subreddit`  Removes your guild from the subscription system.

#### `/threads`
- **add**: `{channel} {title?} {response?}` Adds a channel to the Threads plugins, for each message, a thread will be automatically created with a custom title and custom response (if set, those are optional)
- **remove**: `channel`  Disables the thread functionality


---
### 🤖 Bot related
####  `/invite`
Returns Hans' **invite to server** link and some other details

####  `/support`
Retuns support server, link to GitHub repository for issues and features request.




