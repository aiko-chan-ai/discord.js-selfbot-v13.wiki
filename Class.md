<strong>Copy from Discord.js.org</strong>

# Client

[Extends](https://discord.js.org/#/docs/discord.js/stable/class/Client)

### Constructor
```js
new Discord.Client(options);
```

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| options     | [ClientOptions](https://github.com/aiko-chan-ai/discord.js-selfbot-v13/wiki/Typedefs#clientoptions) | Options for the client |

<details open>
<summary><strong>PROPERTIES</strong></summary>
Extends<br>

+ [relationships](#relationships)
+ [setting](#setting)
+ [password](#password)

</details>

<details open>
<summary><strong>METHODS</strong></summary>
Extends<br>

+ [updateCookie](#updateCookie)
+ [redeemNitro](#redeemnitronitrocode)
+ [customStatusAuto](#customstatusautoclient)
+ [QRLogin](#qrlogindebug)

</details>

<details open>
<summary><strong>EVENTS</strong></summary>
Extends<br>

+ [guildMemberListUpdate](#guildmemberlistupdate)
+ [interactionCreate](#interactioncreate)
+ [interactionSuccess](#interactionsuccess)
+ [interactionFailed](#interactionfailed)
+ [relationshipAdd](#relationshipadd)
+ [relationshipRemove](#relationshipremove)
+ [unhandledPacket](#unhandledpacket)

</details>

### Properties
#### [.relationships](#relationships)
`Relationship Manager (friends, blocked, friend requests)`
<br>
<strong>Type: </strong>[RelationshipsManager](#relationshipsmanager)

#### [.setting](#setting)
`User Settings Manager, you can use it to install like on Discord PC`
<br>
<strong>Type: </strong>[ClientUserSettingManager](https://translate.google.com/?hl=vi&sl=vi&tl=en&text=b%E1%BB%95%20sung%20sau&op=translate)

#### [.password](#password)
`The password is saved to use the required functions`
<br>
<strong>Type: ?</strong>[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

### Methods

#### [.updateCookie()](#updatecookie)
`Update the cookies you use for Selfbot`
<br>
<strong>Returns: </strong>[Promise\<Boolean>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
<br>
<strong>Examples:</strong>
```js
await client.updateCookie();
```

#### [.redeemNitro(nitroCode)](#redeemnitronitrocode)
`Snipe nitro .-.`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| nitroCode     | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | Discord Nitro URL |

<br>

<strong>Returns: </strong>[Promise\<data>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
<br>
<strong>Examples:</strong>
```js
await client.redeemNitro('https://discord.gift/somecode');
```

#### [.customStatusAuto(client)](#customstatusautoclient)
`Sync the status of Discord PC and Selfbot`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| client     | ?[Client](https://discord.js.org/#/docs/discord.js/stable/class/Client) | Discord Client |

<br>

<strong>Returns: </strong>[Promise\<void>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
<br>
<strong>Examples:</strong>
```js
await client.customStatusAuto();
```

#### [QRLogin(debug)](#qrlogindebug)
`Sign in with the QR code on your phone.`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| debug | ?[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | Debug mode |

<br>

<strong>Returns: </strong>[DiscordAuthWebsocket](https://github.com/aiko-chan-ai/discord.js-selfbot-v13/blob/main/src/util/RemoteAuth.js#L23)
<br>
<strong>Examples:</strong>
```js
await client.QRLogin();
```

### Events

#### [guildMemberListUpdate](#guildmemberlistupdate)
`Emitted when opcode 14 is sent from the Gateway, simulates the action when you search for a member in the TextChannel sidebar`
> Only emitted when you use the guild.members.fetch() function, when you do not have the rights to manage members

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| members     | [Collection](https://discord.js.org/#/docs/collection/main/class/Collection) <[Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake), [GuildMember](https://discord.js.org/#/docs/discord.js/stable/class/GuildMember)> | The members in the list |
| guild       | [Guild](https://discord.js.org/#/docs/discord.js/stable/class/Guild) | The guild |
| data       | [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<[Extends](https://luna.gitlab.io/discord-unofficial-docs/lazy_guilds.html)> | Metadata |


#### [interactionCreate](#interactioncreate)
`Emitted when you execute the Slash command`

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| data.nonce     | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | Time when Slash command was sent |
| data.id       | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | idk |


#### [interactionSuccess](#interactionsuccess)
`Emitted when you execute the Slash command and the command is successful`

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| data.nonce     | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | Time when Slash command was sent |
| data.id       | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | idk |


#### [interactionFailed](#interactionfailed)
`Emitted when you execute the Slash command and the command is failed`

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| data.nonce     | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | Time when Slash command was sent |
| data.id       | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | idk |


#### [relationshipAdd](#relationshipadd)
`Got a new relationship`

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| id     | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | User |
| type       | [RelationshipsTypes](https://github.com/aiko-chan-ai/discord.js-selfbot-v13/wiki/Typedefs#relationshiptypes) | Relationship type |


#### [relationshipRemove](#relationshipremove)
`Lost a relationship`

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| id     | [Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake) | User |

#### [unhandledPacket](#unhandledpacket)
`Want to see events hidden by discord ?`

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| packet.op     | [GatewayOpcodes](https://github.com/aiko-chan-ai/discord.js-selfbot-v13/blob/main/src/util/Constants.js#L257) | Enum opcode |
| packet.d       | ?[any]() | Data Response |
| packet.s       | ?[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Sort order of requests to Discord |
| packet.t       | ?[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | Event name |
| shard | [WebSocketShard](https://discord.js.org/#/docs/discord.js/stable/class/WebSocketShard) | Discord WebSocket |

# ChannelManager

[Extends](https://discord.js.org/#/docs/discord.js/stable/class/ChannelManager)

<strong>See here (because I'm lazy .-.)</strong>

+ Method
+ + https://github.com/aiko-chan-ai/discord.js-selfbot-v13/blob/main/Document/Guild.md#group-dm

# PartialGroupDMChannel

[Extends](https://discord.js.org/#/docs/discord.js/stable/class/PartialGroupDMChannel)

<strong>See here (because I'm lazy .-.)</strong>

+ Method + Properties
+ + https://github.com/aiko-chan-ai/discord.js-selfbot-v13/blob/main/Document/Guild.md#group-dm

# Guild

# User + ClientUser

See: https://github.com/aiko-chan-ai/discord.js-selfbot-v13/blob/main/Document/User.md

[Extends](https://discord.js.org/#/docs/discord.js/stable/class/Guild)

<strong>See here (because I'm lazy .-.)</strong>

+ Method
+ + https://github.com/aiko-chan-ai/discord.js-selfbot-v13/blob/main/Document/Guild.md#discord-guild-set-position
+ + https://github.com/aiko-chan-ai/discord.js-selfbot-v13/blob/main/Document/Guild.md#set-community

# Invite

[Extends](https://discord.js.org/#/docs/discord.js/stable/class/Invite)

Represents an invitation to a guild channel.

<details open>
<summary><strong>METHODS</strong></summary>
Extends<br>

+ [acceptInvite](#acceptInviteskip)

</details>

### Methods

#### [.acceptInvite(skip)](#acceptInviteskip)
`Join Server with Invite URL`
<br>
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| skip     | ?[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | Auto skip verify screen |

<strong>Returns: </strong>[Promise\<void>]()
<br>
<strong>Examples:</strong>
```js
await client.fetchInvite('code').then(async invite => {
  await invite.acceptInvite(true); 
});
```
<strong>What is the verify screen?</strong>

<img src='https://cdn.discordapp.com/attachments/820557032016969751/957247688666132520/unknown.png' alt='.'>

<strong>Issues?</strong>

- If you are blocked by HCaptcha, this will not work.

# RelationshipsManager
`Manages API methods for Relationships and stores their cache.`


<details open>
<summary><strong>PROPERTIES</strong></summary>

+ [cache](#cache)
+ [client](#client-1)

</details>

<details open>
<summary><strong>METHODS</strong></summary>

+ [addBlocked](#addblockeduser)
+ [addFriend](#addfrienduser)
+ [deleteBlocked](#deleteblockeduser)
+ [deleteFriend](#deletefrienduser)
+ [fetch](#fetcheuser-options)
+ [resolveId](#resolveiduser)
+ [sendFriendRequest](#sendfriendrequestusername-discriminator)

</details>


### Properties
#### [.cache](#cache)
`The cache of this Manager`
<br>
<strong>Type: </strong>Collection\<Snowflake, [RelationShipsType](https://github.com/aiko-chan-ai/discord.js-selfbot-v13/wiki/Typedefs#relationshiptypes)\>

#### [.client](#client-1)
`[READ-ONLY] The client that instantiated this Manager`
<br>
<strong>Type: </strong>[Client](#client)

### Methods

#### [.addBlocked(user)](#addblockeduser)
`Block a user`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| user     | [UserResolvable](https://discord.js.org/#/docs/discord.js/stable/typedef/UserResolvable) | Discord User |

<strong>Returns: </strong>[Promise\<Boolean>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

#### [.addFriend(user)](#addfrienduser)
`Add a friend on the waiting list as a friend`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| user     | [UserResolvable](https://discord.js.org/#/docs/discord.js/stable/typedef/UserResolvable) | Discord User |

<strong>Returns: </strong>[Promise\<Boolean>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

#### [.deleteBlocked(user)](#deleteblockeduser)
`Remove a blocked user from the list`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| user     | [UserResolvable](https://discord.js.org/#/docs/discord.js/stable/typedef/UserResolvable) | Discord User |

<strong>Returns: </strong>[Promise\<Boolean>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

#### [.deleteFriend(user)](#deletefrienduser)
`Remove a user from friends list`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| user     | [UserResolvable](https://discord.js.org/#/docs/discord.js/stable/typedef/UserResolvable) | Discord User |

<strong>Returns: </strong>[Promise\<Boolean>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

#### [.fetch(user, options)](#fetcheuser-options)
`Fetches member from Discord`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| user     | [UserResolvable](https://discord.js.org/#/docs/discord.js/stable/typedef/UserResolvable) | Discord User |
| options     | ?[BaseFetchOptions](https://discord.js.org/#/docs/discord.js/stable/typedef/BaseFetchOptions) | Options used to fetch data from Discord |

<strong>Returns: </strong>[Promise\<RelationShipsType>](https://github.com/aiko-chan-ai/discord.js-selfbot-v13/wiki/Typedefs#relationshiptypes)

#### [.resolveId(user)](#resolveiduser)
`Resolves a UserResolvable, GuildMemberResolvable, ... to a user id.`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| user     | [UserResolvable](https://discord.js.org/#/docs/discord.js/stable/typedef/UserResolvable) | Discord User |

<strong>Returns: </strong>?[Snowflake](https://discord.js.org/#/docs/discord.js/stable/typedef/Snowflake)

#### [.sendFriendRequest(username, discriminator)](sendfriendrequestusername-discriminator)
`Send a friend request`
| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| username     | [String](https://discord.js.org/#/docs/discord.js/stable/class/User?scrollTo=username) | The username of the user |
| discriminator     | [String](https://discord.js.org/#/docs/discord.js/stable/class/User?scrollTo=discriminator) | A discriminator based on username for the user |

<strong>Returns: </strong>[Promise\<Boolean>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)