If your game is going to be distributed as a Web build on GameJolt, you can execute the method `user_auto_auth()`
which will retrieve the player's username and token via the URL (_or toggle on `auto_auth_in_ready`_).\
When debugging, add `?gjapi_username=<username>&gjapi_token=<token>` to the URL (_replace
\<username\> and \<token\> with your username and token_).

However, if you're distributing it as a program (_or want a manual option_), you can instead use
`user_auth(username, token)` to authenticate the user. Just create a simple "log-in" menu and
have the player enter their username and token.

Next, you can connect the `gamejolt_request_completed` signal to a node. Do this either through the
editor or the code. Here is some example code:

```gdscript
# In the below example, the GameJoltAPI node is a child of this node.

var user_authenticated: bool = false

@onready var gamejolt_api: GameJoltAPI = get_node("GameJoltAPI")
@onready var username_box: LineEdit = get_node("username_box")
@onready var token_box: LineEdit = get_node("token_box")
@onready var login_button: Button = get_node("login_button")

func _ready() -> void: # Connect the signals to the methods in ready.
    login_button.pressed.connect(_on_login_pressed)
    gamejolt_api.gamejolt_request_completed.connect(_on_gamejolt_request_completed)

func _on_login_pressed() -> void:
    gamejolt_api.user_auth(username_box.text, token_box.text)
    login_button.disabled = true

func _on_gamejolt_request_completed(request_type, response) -> void:
    match request_type:
        '/users/auth/':
            user_authenticated = response['success']
            if user_authenticated:
                pass # Add code for when the user is authenticated.
            else:
                pass # Add code for when the user fails to authenticate.
            login_button.disabled = false
        # Use a match statement so you can add more request_types later
```