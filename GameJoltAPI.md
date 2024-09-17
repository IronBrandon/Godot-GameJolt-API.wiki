**Plugin Version**: `0.1`

> <span style="color: blue;">Inherits</span>:
[HTTPRequest](https://docs.godotengine.org/en/4.3/classes/class_httprequest.html) <
[Node](https://docs.godotengine.org/en/4.3/classes/class_node.html) <
[Object](https://docs.godotengine.org/en/4.3/classes/class_object.html)

A simple GameJolt API node.

## Description

**Credits**: Ackens, Piotr Rojewski, Deakcor, and IrønBrandon.

Any methods without a description are untested, if you find any issues please report them in the GitHub repository.

[Official Game API Docs](https://gamejolt.com/game-api/doc)

## Online Tutorials

- [Authenticating Users](https://github.com/IronBrandon/Godot-GameJolt-API#authenticating-users)
- [Unlocking Trophies](https://github.com/IronBrandon/Godot-GameJolt-API#unlocking-tophies)
- [Fetching Any Data](https://github.com/IronBrandon/Godot-GameJolt-API#fetching-any-data)

## Properties (_variables_)

### Export variables

- **`private_key`**`: String`

Your game's private key.

- **`game_id`**`: String`

Your game's ID. This is public, just look at your game's URL and copy the numbers.

- **`auto_batch`**`: bool = true`

Merge queued requests in one batch.

- **`auto_auth_in_ready`**`: bool = false`

Automatically calls the `user_auto_auth()` method during ready.

- **`verbose`**`: bool = false`

Causes funtions to print detailed text.


### Public variables

- **`busy`**`: bool`

If true the GameJoltAPI is currently busy with a GJ call.

- **`queue`**`: Array[Request]`

The current queue of **Request**s.

- **`current_request`**`: Request`

The currently active GameJolt request.
  
## Methods (_functions_)

*Untested in Godot 4.

- `get_username() -> String`

Returns the username cache.

- `get_token() -> String`

Returns the user token cache.

- `time_fetch() -> void`

Fetches the current time.

- *`batch_request(requests: Array[Request], parallel: bool = true, break_on_error: bool = false) -> void`

Calls a batch of **Request**s.

### USERS

- *`user_auto_auth() -> void`

Attempts to automatically authenticate the user with the URL in Web exports.\
When debugging, you can add this to the URL:  `?gjapi_username=<yourusername>&gjapi_token=<yourtoken>`

Request type is "/users/auth/"


- *`user_auth(username: String, token: String) -> void`

Attempts to authenticate a user with the given `username` and `token`.

Request type is "/users/auth/"


- *`user_fetch(username: String, id: int = 0) -> void`

Fetch's the data of either the `username` or user `id`.

Request type is "/users/"


- *`user_friends_fetch() -> void`

Fetch's the currently cached user's friends list.

Request type is "/friends/"


### SESSIONS

- *`session_open() -> void`

Opens a session.

Request type is "/sessions/open/"


- *`session_ping() -> void`

Pings an active session.

Request type is "/sessions/ping/"


- *`session_close() -> void`

Closes the active session.

Request type is "/sessions/close/"


- *`session_check() -> void`

Checks for an active session.

Request type is "/sessions/check/"


### SCORES

- *`scores_fetch(global=false, guest: String = "", limit = null, table_id = null, better_than = null, worse_than = null) -> void`

Fetches a list of scores for cached user, a `guest` or on `global`.\
Leave `guest` empty if you want global or cached user.

Request type is "/scores/"


- *`scores_add(score_string, sort_number, guest: String = "", table_id = null) -> void`

Attempts to add a score to the cached user or guest.
Leave `guest` empty to use the cached user (_User must be authenticated_).


- *`scores_fetch_rank(sort, table_id = null) -> void`

Fetches the rank of a score on a table.

Request type is "/scores/get-rank/"


- *`scores_fetch_tables() -> void`

Fetches a list of high-score tables.

Request type is "/scores/tables/"


### TROPHIES

- *`trophy_fetch(trophy_ids: String, achieved: String = '') -> void`

Fetches trophies.
If you want a specific trophy or set of trophies, pass them through `trophy_ids` as '123456,135792' each separated by commas.\
If you want only achieved or unachieved trophies, pass `achieved` as 'true' or 'false'.

Request type is "/trophies/"


- *`trophy_add_achieved(trophy_id) -> void`

Unlocks the trophy with id `trophy_id` for the authenticated user. _User must be authenticated_

Request type is "/trophies/add-achieved/"


- *`trophy_remove_achieved(trophy_id) -> void`

Removes the trophy with id `trophy_id` from the authenticated user. _User must be authenticated_\
**NOTE**: Only for debugging.

Request type is "/trophies/remove-achieved/"


### DATA STORE

. . . (_documentation unfinished_)
