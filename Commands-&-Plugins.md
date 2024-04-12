Hans has a variety of commands & plug-ins. All are built with `SlashCommandBuilder`.

Legend:
- 🔒 | Data in our DataBase is being encrypted with `aes-256-cbc`

## Plugins
By default, plugins are enabled for the owner with admin privileges. However, you can allow other roles, such as Moderators, to use them by going to `Server Settings -> Integrations -> Hans` and, selecting the specific command you want to change.

You can manage all plugins using the `/plugins` command. This command provides many subcommands, including enabling/disabling specific plugins for your server.


### /plugins toggle
> 🗒️ This will enable/disable the plugin for your server.   
<details>
  <summary>🏞️ Screenshots </summary>
  Hello
</details>


💬 Arguments:
-  `plugin_name` -> The name of the plugin.
-  `plugin_toggle` -> True for enable, False to disable.

### /plugins threads

💬 Arguments:
-  `thread_channel` -> Select the channel you want to act as automatic threads.
-  `toggle` -> Optional, you can use it to disable the functionality in the future, enable per default
-  `thread_title` -> Optional, it will set a custom title to every thread.
-  `thread_automessage` -> Optional, it will send an auto-response.


### /plugins server_activity
💬 Arguments:
-  `server_activity_channel` -> Select the channel where you want the notification of members joining/leaving the server.

### /plugins verify
> 🗒️ A message with the button will be sent in the channel from where the /plugin verify command is run. This is the button the user has to click for verification.  

💬 Arguments:
-  `role` -> Select the role to assign to the user once his captcha challenge is completed.


### /plugins chatgpt
> 🗒️  The `/ask` is limited to 100 commands per day, per guild, and resets at 00:00. You can set up your own key/organization and use it inside your server.  

💬 Arguments:
-  `api_key` -> Your OpenAI API Key | 🔒 
-  `api_key` -> Your OpenAI Organization ID | 🔒 

### /plugins standup
> 🗒️  Allows setting a specific `hour` where a message of a reminder will be posted from Monday to Friday in a specific `#channel` and mentioning a specific `@role`. An automatic thread will be attached to the reminder message where users can fill out the information.

💬 Arguments:
-  `channel` -> Channel where the message will be posted.
-  `hour` -> Time in a 24h format, ex: 11 or 14
-  `message` -> A custom message that will be posted as thread title **(optional)**
-  `role` -> Role to be mentioned **(optional)**

## Commands

### 🛡 Moderation
#### `/moderation`
- **purge {n}** : Purge an `n` amount of messages, max 100 and not older than 15 days (Discord API limit) 

---
### 🎲 Fun & Random
####  `/mock`
Moks a given text, converting it to the famous Sponge-Bob meme format.  

####  `/about @user`
Returns information about the user's profile

---
### 🧰 Utility & Productivity
#### `/weather`
Returns the weather status based on a City

#### `/timezone`
Facilitates international coordination on your Discord server. By setting and comparing time zones, members plan activities, and meetings, or just check in at convenient times. Ideal for global communities and teams.

#### `/events`
Facilitates quick links for adding your upcoming Guild Events to your Google or Outlook calendar.

#### `/ask`
ChatGPT latest model interaction.


---
### 🤖 Bot related
####  `/invite`
Returns Hans' **invite to server** link and some other details

####  `/support`
Returns support server, link to GitHub repository for issues and features requests.


---
### Coming soon:

#### `sentimentAnalysis`
It will analyze a message for sentiment using the `sentiment` lib. This is especially useful in large communities with many channels and your moderators cannot be everywhere. Having those messages with negative sentiments in a specific channel could help.

#### `/tools summarize`
Summarize long text to a maximum of 100 words

#### `/tools message` 💬 WIP still.
Summarize a long discord message to a maximum of 100 words


