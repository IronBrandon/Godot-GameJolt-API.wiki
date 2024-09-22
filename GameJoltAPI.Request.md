**Plugin Versions**: `1.0`, `0.1`

> <span style="color: blue;">Inherits</span>:
[RefCounted](https://docs.godotengine.org/en/4.3/classes/class_refcounted.html) <
[Object](https://docs.godotengine.org/en/4.3/classes/class_object.html)

The class that handles all data for API calls.

## Description

To create a new **GamejoltAPI.Request** type
```gdscript
GameJoltAPI.Request.new("/type/", {}, ["/sub/","/types/"])
```

## Properties (_variables_)

- **`type`**`: String`

The call type, such as "/users/", "/users/auth/", "/scores/", etc.

- **`parameters`**`: Dictionary`

The parameters used for the call.

- **`sub_types`**`: Array = []`

Sub types. Only used for batch requests.