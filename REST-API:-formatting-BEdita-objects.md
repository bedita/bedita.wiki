To respond with consistent data the BEdita object types are transformed and formatted using `ApiFormatterComponent` that deals with cleaning objects from useless data and casting and trasforming some fields in correct format.

If you have a look at `/objects/:id` response you'll see that fields as 'id' are **integer** other like 'latitude' and 'longitude' of geo tag are **float** and dates are formatted in **ISO-8601**. `ApiFormatterComponent` with a little help from Models takes care of it.

When you load an object or list of objects you should always use `ApiFromatterComponent` to have data always formatted in the same way.

```php
// load an object
$object = $this->loadObj($id);
$result = $this->ApiFormatter->formatObject($object); 
// in $result['object'] you have the formatted object

// list of objects
$objects = $this->loadSectionObjects($id, array('itemsTogether' => true));
$result = $this->ApiFormatter->formatObjects($objects['children']);
// in $result['objects'] you have the formatted objects
```

## Help ApiFormatter to cast object fields in the right way

When formatting BEdita object `ApiFormatter` asks help to related object type Model to know which fields have to be cast in the right type.

## Remove unwanted fields

## Keep fields that are removed by default