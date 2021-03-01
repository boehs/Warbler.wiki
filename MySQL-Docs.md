# MySQL

## Table 

| Name | FieldType | Description |
|-|-|-|
| `userId` | int | The snowflake id of a punished user |
| `punishTier` | int | The tier a given user is on (does not necessarily represent if the user is currently serving a punishment, as it may decrease (every two weeks!) before a users punishment is over), serves as a baseline for future punishments)  |
| `punishTime` | int (UnixTime) | The time a user received the punishment they are currently serving, may be empty if user has points but their punishment has ended |
| `punishLength` | int (Seconds) | The length of a punishment a user is serving, may be empty if user has points but their punishment has ended |
| `punishType` | str | `m`, or `b` = mute or ban so that when it comes time to revoke a punishment the bot knows what to remove, may be empty if user has points but their punishment has ended |
| `updateTime` | int (time) | represents the last time that a row was updated (by punishment or by auto point removal

## Math

* if `punishTime` + `punishLength` = Current Time than remove the punishment corresponding to `punishType`