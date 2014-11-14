# 3 level structure #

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
      "objectType": "Area",
      "title": "Publication Title",
      "description": "Publication Description"
    },
    {
      "id": 2,
      "objectType": "Section",
      "title": "First Section",
      "description": "First Section Description"
    },
    {
      "id": 3,
      "objectType": "Section",
      "title": "Second Section",
      "description": "Second Section Description"
    },
    {
      "id": 4,
      "objectType": "Document",
      "parents": [2, 3],
      "title": "Document Title",
      "description": "Document Description",
      "customProperties": []
    },
    {
      "id": 5,
      "objectType": "Image",
      "title": "Image Title",
      "description": "Image Description",
      "uri": "/path/to/image.jpg"
    },
    {
      "id": 6,
      "objectType": "CustomType",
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
      "params":[]
    },
    {
      "idLeft": 5,
      "idRight": 4,
      "switch": "attach",
      "params":[]
    }
  ]
}
```

## Importing data ##

### Section import example ###