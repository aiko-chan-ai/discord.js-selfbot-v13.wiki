# ClientOptions

[Extends](https://discord.js.org/#/docs/discord.js/stable/typedef/ClientOptions)

Options for a client.

<strong>Types</strong>
- [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)

<strong>Properties</strong>
| PARAMETER |	TYPE |	OPTIONAL |	DEFAULT |	DESCRIPTION|
| :----: | :----: | :----: | :----: | :----: |
| checkUpdate | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `true` | Check for module updates at startup |
| readyStatus | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | Sync state with Discord Client on startup |
| autoCookie | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `true` | Automatically add Cookies to Request on startup |

# RelationshipTypes
The type of an [RelationshipsManager](https://github.com/aiko-chan-ai/discord.js-selfbot-v13/wiki/Class#relationshipsmanager) object:

+ `FRIEND`
+ `BLOCKED`
+ `INCOMING_REQUEST`
+ `OUTGOING_REQUEST`

See also: https://luna.gitlab.io/discord-unofficial-docs/relationships.html#relationshiptype-enum

<strong>Types</strong>
+ [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)