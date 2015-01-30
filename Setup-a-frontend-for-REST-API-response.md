## Enable the API
In order to enable the API on your frontend, you have to:

- checkout the branch [issue/558-api-rest](https://github.com/bedita/bedita/tree/issue/558-api-rest)
- create a new Api Controller in your frontend
```php
<?php

require(BEDITA_CORE_PATH . DS . 'controllers' . DS . 'api_base_controller.php');

class ApiController extends ApiBaseController {
    //...
}

?>
```
- create a new route rule in your frontend 
```php
Router::connect('/your/api/address/*', array('controller' => 'api', 'action' => 'route'));
```

That's all!
***
### Do you need Session API?
Just remember to configure your frontend in order to prevent the session autostart. Edit your `core.php` file:
```php
Configure::write('Session.start', false);
```

***
### Old frontend version

After [#570](https://github.com/bedita/bedita/issues/570) we have implemented a new (and better) way to handle Exceptions. Remember to update your frontend `index.php` file:
```php
if (isset($_GET['url']) && $_GET['url'] === 'favicon.ico') {
	return;
} else {
	$Dispatcher=new Dispatcher();
	$Dispatcher->dispatch();
}
```