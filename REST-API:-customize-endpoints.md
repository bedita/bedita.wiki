## Custom endpoints

Once you have enabled a frontend to consume API you have a set of default available endpoints visible pointing the browser to your API base url.

Sometimes you would want to define other endpoints to serve your custom data at clients. You can do it simply override the `$endpoints` attribute of `ApiBaseController`.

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

## Blacklist endpoints

In some situations you will not want to expose some or all default endpoints, so in order to disable them it is possible to define a blacklist. 
After that calling those endpoints the response will be a **405** HTTP error status code (Method Not Allowed).

For example to blacklist 'auth' and 'objects' endpoints, in your `ApiController` override `$blacklistEndPoints` writing

```php
protected $blacklistEndPoints = array('auth', 'objects');
```

Now, pointing to API base url you shouldn't see 'auth' and 'objects' endpoints anymore.

Pointing to them directly and you will receive a 405 HTTP error.

## Enable special object types endpoints

If you need you can also enable some special endpoint disabled by default. Those endpoints refer to BEdita object types mapping them to their pluralize form. So if you want to enable `/documents` end `/galleries` endpoints you have to edit `ApiController`

```php
protected $whitelistObjectTypes = array('document', 'gallery');
```

These special endpoints automatically filter response objects through the object type related.

Again go to API base url to see 'documents' and 'galleries' added to endpoints list.

**Note that those special endpoints work only for GET requests.**