_Be sure to read the [Authenticating Users](Authenticating-Users) tutorial before this one._

In the method `GameJoltAPI.gamejolt_request_completed` is connected to, add '/trophies/add-achieved/'
to your `match request_type` statement:

```gdscript
func _on_gamejolt_request_completed(request_type, response) -> void:
    match request_type:
        '/users/auth/':
            user_authenticated = response['success']
        '/trophies/add-achieved/':
            if response['success']:
                print("Trophy Achieved!")
            else:
                print("Achieve Failed: ", response['message'])
```

> _Note the `response` Dictionary has the same contents laid out in the official [GameJolt API docs](https://gamejolt.com/game-api/doc/trophies/add-achieved)'
> `trophies/add-achieved` section._

Next, add the following method call to a method you can easily call in-game, such
as one that runs when a button is clicked, an enemy is killed, etc.:

```gdscript
gamejolt_api.trophy_add_achieved('<yourtrophyid>')
```

Finally, run your project, make sure you're authenticated in-game, and do the action that should run
the method with the `trophy_add_achieved()` call.

If it was a success, it should print out "Trophy Achieved!". If you receive "Achieve Failed: ..." you
can debug it by reading the given error.