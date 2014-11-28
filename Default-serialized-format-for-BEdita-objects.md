# format: 3 level structure #

 * tree sections tree - most descriptive, could also be avoided
 * objects a flat list of objects of all types, with their attributes, tree position, custom properties....
 * relations object relations

## json example ##

Example: 1 publication, 2 sections, 1 document (in both sections) with attached image, 1 custom type object.

```
{
  // sections tree description  
  "tree":{
    "root": 1,
    "sections":[
      {
        "id":2,
        "parent": 1
      },
      {
        "id":3,
        "parent": 1
      }
    ]
  },

  // BEdita objects
  // reserved property names: id, objectType, parents, categories, customProperties
  // other properties may use their names
  "objects":[   
    {
      "id": 1,  // generic alphanumeric unique id or name - BEdita id will be different
      "objectType": "area",
      "title": "Publication Title",
      "description": "Publication Description"
    },
    {
      "id": 2,
      "objectType": "section",
      "title": "First Section",
      "description": "First Section Description"
    },
    {
      "id": 3,
      "objectType": "section",
      "title": "Second Section",
      "description": "Second Section Description"
    },
    {
      "id": 4,
      "objectType": "document",
      "parents": [2, 3],
      "title": "Document Title",
      "description": "Document Description",
      "customProperties": {}
    },
    {
      "id": 5,
      "objectType": "image",
      "title": "Image Title",
      "description": "Image Description",
      "uri": "/path/to/image.jpg"
    },
    {
      "id": 6,
      "objectType": "custom_type",
      "title": "Custom Title",
      "description": "Custom Description",

      // obj specific properties
      "newStringProperty": "custom value",
      "newIntProperty": 12345
    }
  ],

  // object relations
  "relations":[
    {
      "idLeft": 4,
      "idRight": 5,
      "switch": "attach",
      "params": {}
    },
    {
      "idLeft": 5,
      "idRight": 4,
      "switch": "attach",
      "params": {}
    }
  ]
}
```

### Alternative Structure ###

Evaluate if it's better. Changes involve only objects (it uses id as key) and relations (it uses switch as key)

```
"objects": {

    1: {
        "id": 1,
        "objectType": "custom_type",
        "title": "Custom Title",
        "description": "Custom Description",
    },
    34: {... }

}

 "relations": {
    "attach" : [{
      "idLeft": 4,
      "idRight": 5,
      "switch": "attach",
      "params": {}
    },
    ...
    ],
    "seealso": []
  },
```


# operations #

## Importing/exporting data ##

### Section import example ###

Example: 1 section, 2 documents (both inside the section) with attached image, 1 relation between documents.
Algorithm (briefly):

1. cycle over ```json["tree"]["sections"]``` items: creating bedita section(s) and tracking association ```Section.id``` (new object id) - ```json["tree"]["sections"]["id"]``` (import object id)
2. cycle over ```json["objects"]``` items: creating bedita objects and tracking association ```BEObject.id``` (new object id) - ```json["objects"]["id"]``` (import object id)
3. cycle over ```json["relations"]``` items: creating bedita relations

#### Object collision policies ####

An object is already present in the BEdita system.
Possible policies:

* a) Merge: merge relations (always for imported objects)
* b) New: create new object with new nickname
* c) Override: remove object with same nickname (default)
* d) Ignore: ignore object
* e) Update: merge relations and update data

#### Media file import ####

* a) Media filesystem is copied in a new folder ```MEDIA_ROOT/import-<timestamp>/ ```.
* b) Upload each single media using BEdita API

Solution a) seems straight, faster than b).