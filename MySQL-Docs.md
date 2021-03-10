# MySQL

## Table 

| Name | Data Type | Description |
|-|-|-|
| `id` | bigint(20) unsigned | row id. used as `PRI` key |
| `userId` | bigint(20) unsigned | The snowflake id of a punished user |
| `guildId` | bigint(20) unsigned | The id of the guild given user was punished in |
| `punishTier` | tinyint(2) unsigned | The tier a given user is on (does not necessarily represent if the user is currently serving a punishment, as it may decrease (every two weeks!) before a users punishment is over), serves as a baseline for future punishments)  |
| `punishTime` | bigint(20) unsigned | The time a user received the punishment they are currently serving, may be empty if user has points but their punishment has ended |
| `punishLength` | int(10) unsigned | The length of a punishment a user is serving, may be empty if user has points but their punishment has ended |
| `punishType` | tinytext | `m`, or `b`, or `p` = mute or ban or permaban - so that when it comes time to revoke a punishment the bot knows what to remove, may be empty if user has points but their punishment has ended |
| `updateTime` | datetime | represents the last time that a row was updated (by any means)

## Math

* if `punishTime` + `punishLength` = Current Time than remove the punishment corresponding to `punishType`