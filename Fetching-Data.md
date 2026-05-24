_Be sure to read the [Authenticating Users](Authenticating-Users) tutorial before this one._

Fetching any data from GameJolt is pretty easy. For example, if you want to fetch the
time, add the `request_type` '/time/' to your match statement, receive any data from [Time Fetch's
returns](https://gamejolt.com/game-api/doc/time/fetch) via `response`, and then call
`gamejolt_api.time_fetch()` from the `_ready()` method. Example:

```gdscript
func _on_gamejolt_request_completed(request_type, response) -> void:
    match request_type:
        "/users/auth/":
            user_authenticated = response['success']
        "/time/":
            print("Date: ",response['year'],".",response['month'],".",response['day'])
```

> Note the difference between "Fetch" and "Get" as all the API call methods do
> not directly return data, but some of the GameJoltAPI's methods, such as
> `get_username()` and `get_token()` do.

What if you want to check for the current user's best score?

Once again, add a new `request_type` as "/scores/". In the official GameJolt Docs, you will see everything the `response` can contain for the "/scores/" type.\
For testing purposes, we will add the `scores_fetch()` method after authentication.

```gdscript
func _on_gamejolt_request_completed(request_type, response) -> void:
    match request_type:
        "/users/auth/":
            user_authenticated = response['success']
            if response['success']:
                gamejolt_api.scores_fetch()
        "/scores/":
            if response['success']:
                if response['scores'] is Array:
                    print("User ",response['scores'][0]['user'],"'s Best Score: ", 
                        response['scores'][0]['score'])
            else:
                print("Score Fetch Failed! Error: ", response['message'])
```

Here's an example output:

`User nilllzz's Best Score: 234 Coins`

If you replace `[0]['score']` with `[0]['sort']` it will print out the integer value of the score instead (_you get `234` as an int instead of `"234 Coins"` as a String_)