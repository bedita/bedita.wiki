# Custom endpoints

Once you have enabled a frontend to consume API you have a set of default endpoints visible pointing the browser to your API base url.

Very often you would want to define other endpoints to serve your custom data at clients. You can do it simply override the `$endpoints` attribute of `ApiBaseController`.

Write in your `ApiController`

```php
protected $endPoints = array('friends');
```

and define the related custom method that will handle the data to show

```php
protected function friends() {
    $friendsList = array('Tom', 'Jerry');
    $this->setData($friendsList);
}
```

The `setData()` method takes care of put `$friendsList` array inside response `data` key. Point the browser to your API base url you should see 'friends' in the endpoints list and if you go to `/api/base/url/friends` you should see

```json
{
    "api": "friends",
    "data": [
        "Tom",
        "Jerry"
    ],
    "method": "get",
    "params": [],
    "url": "friends"
}
```

# Blacklist endpoints

In some situations you couldn't want to expose those endpoints, so in order to disable default endpoints it is possible to define a blacklist of them. 
Calling those endpoints the response will be a 405 http error (Method Not Allowed).

In your `ApiController` override `$blacklistEndPoints` and, for example, to blacklist 'auth' and 'objects' endpoints

```php
protected $blacklistEndPoints = array('auth', 'objects');
```

Now, pointing to API base url you shouldn't see `/auth` and `/objects` endpoints anymore.

# Enable special object types endpoints