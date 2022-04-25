<strong>Copy from Discord.js.org</strong>

# Client

## Constructor
```js
new Discord.Client(options);
```

| PARAMETER   | TYPE        | DESCRIPTION |
| :-----------: | :-----------: |  :-----------: |
| options     | [ClientOptions](https://discord.js.org/#/docs/discord.js/stable/typedef/ClientOptions) | Options for the client |

<details open>
<summary><strong>PROPERTIES</strong></summary>
Extends<br>

+ [relationships](#)
+ [setting](#)
+ [password](#)

</details>

<details open>
<summary><strong>METHODS</strong></summary>
Extends<br>

+ [updateCookie](#)
+ [redeemNitro](#)
+ [customStatusAuto](#)

</details>

<details open>
<summary><strong>EVENTS</strong></summary>
Extends<br>

+ [guildMemberListUpdate](#)
+ [interactionCreate](#)
+ [interactionSuccess](#)
+ [interactionFailed](#)
+ [relationshipAdd](#)
+ [relationshipRemove](#)
+ [unhandledPacket](#)

</details>

### Properties
#### [.relationships](#relationships)
`Relationship Manager (friends, blocked, friend requests)`
<br>
<strong>Type: </strong>[RelationshipsManager](https://translate.google.com/?hl=vi&sl=vi&tl=en&text=b%E1%BB%95%20sung%20sau&op=translate)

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

### Events
Add later