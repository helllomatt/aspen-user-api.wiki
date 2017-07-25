# Aspen User API Wiki

Learn how to do things, etc.. you get the idea. I can't delete this page.

- [HTTP API Reference](https://github.com/helllomatt/aspen-user-api/wiki/HTTP-API)
- [PHP Reference](https://github.com/helllomatt/aspen-user-api/wiki/PHP)

# Custom User Class
Copypasta `vendor/helllomatt/aspen-user-api/src/user.php` into another file of your choosing.

__In the new class, extend the Users\User class, and implement the UserInterface__
```php
namespace Custom;

class User extends Users\User implements Users\UserInterface {
    ...
}
```

__In the `index.php` file, add the new class to the config__
```php
...

Config::add('user-class', 'Custom\\User');

...
```

__In your composer config, autoload the custom namespace__
```json
"autoload": {
    "psr-4": {
        "Custom\\": "custom/",
        ...
    }
}
```

# Custom Login Check
This is used if you need to define a different way to check passwords, other than `password_verify`.

__Create a file to put the function in__
```php
// custom/user-auth.php

function verify_password_override($given_pass, $user_pass) {
    return $given_pass == $user_pass;
}
```

__In the `index.php` file, add the override function to the config__
```
...

Config::add('user-auth-function', 'verify_password_override');

...
```

__In your composer config, autoload the file__
```json
"autoload": {
    "files": ["custom/user-auth.php"],
    ...
}
```