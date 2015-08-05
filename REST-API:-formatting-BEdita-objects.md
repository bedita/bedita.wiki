To respond with consistent data the BEdita object types are transformed and formatted using the `ApiFormatter` Component that deals with cleaning objects from useless data and casting and trasforming some fields in correct format.

If you have a look at `/objects/:id` response you'll see that fields as 'id' are **integer** other like 'latitude' and 'longitude' of geo tag are **float** and dates are formatted in **ISO-8601**. `ApiFormatter` Component with a little help from Models takes care of it.

When you load an object or list of objects you should always use the `ApiFromatter` Component to have data always formatted in the same way.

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

When formatting BEdita object `ApiFormatter` asks help to related object type Model to know which fields have to be cast in the right type. Basically every object type returns an array of fields that are defined in database as 'integer', 'float', 'date', 'datetime'. This array is returned from `BEAppObjectModel::apiTransformer()` method and return something similar to

```php
array(
    'id' => 'integer',
    'start_date' => 'datetime',
    'end_date' => 'datetime',
    'duration' => 'integer',
    'object_type_id' => 'integer',
    'created' => 'datetime',
    'modified' => 'datetime',
    'valid' => 'boolean',
    'user_created' => 'integer',
    'user_modified' => 'integer',
    'fixed' => 'boolean',
    'GeoTag' => array(
        'id' => 'integer',
        'object_id' => 'integer',
        'latitude' => 'float',
        'longitude' => 'float',
        'gmaps_lookat' => array(
            'latitude' => 'float',
            'longitude' => 'float',
            'zoom' => 'integer',
        )

    )
    'Tag' => array(
        'id' => 'integer',
        'area_id' => 'integer',
        'object_type_id' => 'integer',
        'priority' => 'integer',
        'parent_id' => 'integer',
    ),
    'Category' => array(
        'id' => 'integer',
        'area_id' => 'integer',
        'object_type_id' => 'integer',
        'priority' => 'integer',
        'parent_id' => 'integer',
    )
)
```

By default only tables that form the object chain plus 'categories', 'tags' and 'geo_tags' are automatically returned, but you can override that method to customize the result.
For example the `Event` model add to basic transformer the `DateItem` transformer:

```php
public function apiTransformer(array $options = array()) {
    $transformer = parent::apiTransformer($options);
    $transformer['DateItem'] = $this->DateItem->apiTransformer($options);
    return $transformer;
}
```

## Remove unwanted fields

## Keep fields that are removed by default