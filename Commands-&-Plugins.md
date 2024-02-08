Hans has a variety of commands & plug-ins. All are built with `SlashCommandBuilder`.

Legend:
- 🔒 | Data in our DataBase is being encrypted with `aes-256-cbc`

## Plugins
By default, plugins are enabled for the owner with admin privileges. However, you can allow other roles, such as Moderators, to use them by going to `Server Settings -> Integrations -> Hans` and, selecting the specific command you want to change.

You can manage all plugins using the /plugins command. This command provides many subcommands, including enabling/disabling specific plugins for your server.

### List of available plugins:

| Name                | Category      | Description                                                                                   |
|---------------------|---------------|-----------------------------------------------------------------------------------------------|
| serverMembersActivity | server        | Notifies to a specific channel when a new member joins/leaves the server.                    |
| serverMessagesLogs   | moderation    | Logs messages those are deleted or edited into a specific channel.                           |
| removeLinks          | moderation    | Removes any links posted in a channel, with the option to allow specific roles or links to be posted. |
| chatGtp              | productivity  | Enables a conversation with ChatGPT, an AI chatbot.                                          |
| threads              | server        | Allows for the automatic creation of threads in a specific channel.                           |


### /plugin toggle
> 🗒️ This will enable/disable the plugin for your server.   

💬 Arguments:
-  `plugin_name` -> The name of the plugin.
-  `plugin_toggle` -> True for enable, False to disable.

### /plugin threads

💬 Arguments:
-  `thread_channel` -> Select the channel you want to act as automatic threads.
-  `toggle` -> Optional, you can use it to disable the functionality in the future, enable per default
-  `thread_title` -> Optional, it will set a custom title to every thread.
-  `thread_automessage` -> Optional, it will send an auto-response.


### /plugin server_activity
💬 Arguments:
-  `server_activity_channel` -> Select the channel where you want the notification of members joining/leaving the server.

### /plugin verify
> 🗒️ A message with the button will be sent in the channel from where the /plugin verify command is run. This is the button the user has to click for verification.
💬 Arguments:
-  `role` -> Select the role to assign to the user once his captcha challenge is completed.


### /plugin chatgpt
> 🗒️  The `/ask` is limited to 100 commands per day, per guild, and resets at 00:00. You can set up your own key/organization and use it inside your server.  

💬 Arguments:
-  `api_key` -> Your OpenAI API Key | 🔒 
-  `api_key` -> Your OpenAI Organization ID | 🔒 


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
ChatGPT model `3.5-turbo` interaction 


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


