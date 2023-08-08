## Basic Application

Now, it's time to create your first application. Below, we create a simple route, that responds to a GET-request to a profile page. We assume, that you have implemented some user-controlling class, we called it SomeController below.

```php
require __DIR__ . "/../vendor/autoload.php";

use Quicky\Http\Request;
use Quicky\Http\Response;
use Quicky\App;

$app = App::create();

/* A basic app example */
App::route("GET", "/profile/@id", function(Request $request, Response $response) {
    $userData = SomeController::findUserById($request->getArg("id"));
    $response->render('profile', array(
        "USER_NAME" => $userData["userName"],
        "USER_NICK" => $userData["userNick"],
        "USER_ID" => $userData["userID"],
        "USER_PROFILE_PIC" => $userData["userProfilePic"]
    ));
    return $response;
});

$app->run();
```

The above code will call your controlling class with the requested UserID as argument. The ID will be passed as url part. The response then is inserted in a view called "profile", where the keys of the associative array are the placeholder names, and the values the corresponding to-replace-with values.

## Command-line Interface

You can control and configure the framework using the console. To do so, use the following commands:
```
Legend: <mandatory> [optional]

php quicky-cli start [address] [port]
php quicky-cli config restore
php quicky-cli config set <field> <value>
php quicky-cli clear cache
php quicky-cli clear logs
php quicky-cli debug
```