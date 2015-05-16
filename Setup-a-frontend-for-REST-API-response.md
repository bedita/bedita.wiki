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

- define `$config['api']['baseUrl']` with your API url. If you have updated the `routes.php` in your `config` path, you are now ok, otherwise:

- create a new route rule in your frontend 

		Router::connect('/your/api/address/*', array('controller' => 'api', 'action' => 'route'));

That's all!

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

Also make sure you have defined ```views/errors/error.tpl``` in your frontend for generic error handling. 