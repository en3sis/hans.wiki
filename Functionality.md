Hans has a variety of commands. All built with `SlashCommandBuilder` 

### 🛡 Moderation
#### `messageUpdate, messageDelete`
You can enable a channel for the bot to report modified messages or removed ones. This is specially useful when someone goes over the `OK` line and then they try to hide it.

#### `sentimentAnalysis`
It will analyse a message for sentiment using the `sentiment` lib. This is specially useful in large communities with lots of channels and your moderators cannot be everywhere. Having those messages with negative sentiment into a specific channel could help.
> Can be enabled with `/moderation sentiment` command.

#### `links`
TBI: Not ready yet, it will remove links that are not allowed based on regex. This is specially useful when trying to avoid people getting scammed or hacked with fake discord Nitro links.

---
### 🎲 Random & Fun
#### `guildAdd, guildRemove`
Enable a channel to show an embed for user join/leave activity.

---
### 🧰 Utility
#### `threads`
`add, remove`: Allows you to automatically create threads in specific channels. When a user writes a message, an automatic thread is created. This is specially useful if you're looking at keeping channels clean and on-topic. 
> Can be enabled with `/threads` command.

#### `reddit`
`subscribe, unsubscribe`: It will scan a given subreddit for the latest post, then, check all the guilds subscribed to that subreddit and notify in a specific channel. 
> Can be enabled with `/reddit` command.



