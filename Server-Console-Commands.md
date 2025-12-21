## List of available commands
> Commands are entered directly in the server console

| Command        | Description                                                       | Example           |
|----------------|-------------------------------------------------------------------|-------------------|
| announcement   | sends a global message to all players                                        | `announcement [message:string]` |
| api            | enables or disables api access for an account                                | `api [account-name:string] [access:bool]` |
| apigrant       | enables extra api access roles for a account. (Options: UserQuery, UserManage) | `apigrant [account-name:string] [role:string]` |
| apirevoke      | revokes extra api access roles for a account. (Options: UserQuery, UserManage) | `apirevoke [account-name:string] [role:string]` |
| apiroles       | lists extra api access roles for an account (Options: UserQuery, UserManage)  | `apiroles [account-name:string]` |
| ban            | bans a player from the server                                                | `ban [player-name:string] [duration:int] [ip-ban:bool] [reason:string]` |
| cps            | prints the current server cps                                                | `cps [operation:string]` |
| exit           | closes the server                                                            | `exit` |
| help           | displays list of available commands                                          | `help` |
| kick           | kicks a player from the server                                               | `kick [player-name:string]` |
| setvar         | sets a variable by id; e.g. 'setvar <id> true'                               | ` setvar [id:string] [value:string]` |
| getvar         | gets a variable by id                                                        | `getvar [id:string]` |
| listvars       | queries for server variables by page/page size; e.g. 'listvars 1 10'         | `listvars [page:int] [page-size:int]` |
| kill           | kills a player on the server                                                 | `kill [player-name:string]` |
| makeprivate    | Makes the server private and can only be accessed by admins.                 | `makeprivate` |
| makepublic     | Makes the server public to all players.                                      | `makepublic` |
| metrics        | enables or disables metrics collection                                       | `metrics [operation:string]` |
| migrate        | walks you through migrating your player or game database between sqlite and mysql | `migrate` |
| mute           | mutes a player preventing them from talking                                  | `mute [player-name:string] [duration:int] [ip-ban:bool [reason:string]` |
| netdebug       | -                                                                           | `netdebug` |
| onlinelist     | shows all players online                                                     | `onlinelist` |
| panic          | collects and dumps information -- THIS WILL CRASH YOUR SERVER                | `panic` |
| power          | sets the administrative access of a user                                     | `power [player-name:string] [access:Access]` |
| poweracc       | sets the administrative access of an account                                 | `poweracc [account-name:string] [access:Access]` |
| unban          | unbans a player from the server                                              | `unban [player-name:string]` |
| unmute         | unmutes a player allowing them to talk                                       | `unmute [player-name:string]` |
