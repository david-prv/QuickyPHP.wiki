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

## First Application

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

## Successful Bootstrapping

The concept of bootstrapping is to create and define the behaviour of a the application before the initial bootup. This can be done via so-called bootstrap-files. This file is then included as a constructor, which means, that the returned object must be of type `App`. The bootstrap-files of QuickyPHP are located at `/bootstrap`.

Example:
```php
use Quicky\App;
use Quicky\AppFactory;
use Quicky\Middlewares\LoggingMiddleware;

$app = AppFactory::empty()
    ->state("production")
    ->middleware(LoggingMiddleware::class)
    ->build();

App::session()->start();

require_once("./routes/web.php");

return $app;
```
As you may notice, the routes are defined separately from the application definition. Take a look into `/routes`:

```php
use Quicky\App;
use Quicky\Http\Request;
use Quicky\Http\Response;

// App::route("METHOD", "PATH", CALLBACK);

App::route("GET", "/", function (Request $request, Response $response) {
    $response->render("index", array(
        "APP_VERSION" => App::config()->getProject("version"),
        "REQ_REF_ID" => $request->getID(),
        "SHOW_BANNER" => "hidden",
        "BANNER_PRIORITY" => ""
    ));

    return $response;
});
```
For more details, consult the Router-section below or the dedicated chapter in this wiki.

## Basic Configuration
Configuration-File: `/resources/config/config.json` (don't confuse with `default.json`, which is used for config rollbacks)
```json
{
  "project": {
    "name": "Quicky - PHP Framework",
    "author": "Your Name",
    "version": "0.0.4-pre",
    "env": "development"
  },
  "cache": {
    "enabled": true,
    "expires": 3600,
    "path": "/cache"
  },
  "views": "/resources/views",
  "storage": "/storage",
  "logs": "/storage/logs",
  "legacy-check": true
}
```

**project.name**
> The project's title/name

**project.author**
> Your name or the name of your company

**project.version**
> Defines the QuickyPHP version, but can also be used to represent the version of your project

**project.env**
> Defines the current state of the application. Depending on that state, the framework will automatically set error handlers for production systems, such that a dirty crash is being catched.

**cache.enabled**
> Enable/Disable caching in general

**cache.expires**
> Iff available, this integer will be used as cache expiration time

**cache.path**
> Defines the location for temporary cache files

**views**
> Defines the location for the view related files (HTML5 templates)

**storage**
> Defines the location for the file storage

**logs**
> Defines the location for the QuickyPHP logs

**legacy-check**
> Defines whether the framework should check and complain about the currently used PHP version