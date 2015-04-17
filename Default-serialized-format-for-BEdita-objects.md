# Format: 4-level structure #

 * **config** - declarations for specific settings (i.e. customProperties)
 * **tree** sections tree - most descriptive, could also be avoided
 * **objects** a flat list of objects of all types, with their attributes, tree position, custom properties....
 * **relations** object relations

## JSON example ##

Example: 1 publication, 2 sections, 1 document (in both sections) with attached image, 1 custom type object.

**Note**: this JSON example contains comments for documentation purposes only, comments are not supported by JSON standard and must not be used in actual JSON files.

```javascript
{

  // config data
  "config": {
    // if customProperty exists with different dataType or options list,
    // conflict should be managed somehow (error? ...)
    "customProperties": [
      {
        "name": "PropertyName1",
        "objectType": "document",
        "dataType": "text" // can be number, date, text, options
      },
      {
        "name": "PropertyName2",
        "objectType": "document",
        "dataType": "options",
        "options": [ "val1", "val2" ],
        "multipleChoice": true
      },
    ]
  },

  // sections tree description  
  "tree": {
    "roots": [1],
    "sections": [
      {
        "id":2,
        "menu": 1, // optional, default 1
        "parent": 1,
        "priority": 1, // optional
        "priority_order": "asc", // optional
        "syndicate": "off" // optional
      },
      {
        "id":3,
        "parent": 1,
        "priority": 2 // optional
      }
    ]
  },

  // BEdita objects
  // reserved property names: id, objectType, parents, categories, tags, customProperties
  // other properties may use their names
  "objects": [   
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
      "parents": [
            {
                  "id": 2,
                  "priority": 1, // optional
                  "menu": 0 // optional, default 0
            },
            {
                  "id": 3,
                  "priority": 99 // optional
            }
      ],
      "title": "Document Title",
      "description": "Document Description",

      // custom properties must be defined in JSON config.customProperties
      "customProperties": [    
         {
           "name": "PropertyName1",  // property name (as in properties.name)
           "value": "Property Value1"
         },
         {
           "name": "PropertyName2",
           "value": "Property Value2"
         }
       ],
      
      // default behaviour: missing categories are created
      "categories": [    
            {
             "name": "category1",  // url friendly unique name
             "label": "Category 1" // label (optional)
            },
            {
              "name": "category2"
            }
       ],

      // missing tags are created
      "tags": ["Tag1", "Tag2"]
    },
    {
      "id": 5,
      "objectType": "image",
      "title": "Image Title",
      "description": "Image Description",
      "uri": "/path/to/image.jpg" // relative path to source media root or aboslute URL (e.g. http)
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
  "relations": [
    {
      "idLeft": 4,
      "idRight": 5,
      "switch": "attach",
      "params": {}
    }  // Relations must be written in tree just once. Inverse relations are automatically created.
  ]
}
```


### Alternative Structure ###

Evaluate if it's better. Changes involve only objects (it uses id as key) and relations (it uses switch as key)

```javascript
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

## XML Example ##
This is an early draft. The XML format aims to be as similar as possible to the JSON standard, as it will be automatically converted into the JSON format, then imported as that.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bedita xmlns:bedita="http://bedita.com/bedita">
	<tree>
		<roots bedita:array="array">1</roots>

		<sections bedita:array="array">
			<id>2</id>
			<parent>1</parent>
			<priority>1</priority>
		</sections>
		<sections bedita:array="array">
			<id>3</id>
			<parent>1</parent>
			<priority>2</priority>
		</sections>
	</tree>

	<objects bedita:array="array">
		<id>1</id>
		<objectType>area</objectType>
		<title>Publication Title</title>
		<description>Publication Description</description>
	</objects>
	<objects bedita:array="array">
		<id>2</id>
		<objectType>section</objectType>
		<title>First Section</title>
		<description>First Section Description</description>
	</objects>
	<objects bedita:array="array">
		<id>3</id>
		<objectType>section</objectType>
		<title>Second Section</title>
		<description>Second Section Description</description>
	</objects>
	<objects bedita:array="array">
		<id>4</id>
		<objectType>document</objectType>
		<title>Document Title</title>
		<description>
<![CDATA[
<p>
	HTML <i>Document</i> Description.
</p>
]]>
		</description>

		<!-- Custom defined properties. -->
		<customProperties bedita:array="array">
			<name>custom-prop-1</name>
			<value>Value 1</value>
		</customProperties>
		<customProperties bedita:array="array">
			<name>custom-prop-2</name>
			<value><![CDATA[{"a": "A", "b": ["B", "BB"]}]]></value>
		</customProperties>
	</objects>
	<objects bedita:array="array">
		<id>5</id>
		<objectType>image</objectType>
		<title>Image Title</title>
		<description>Image Description</description>
		<uri>/path/to/image.jpg</uri>

		<!-- Custom defined properties. -->
		<customProperties bedita:array="array">
			<name>prop1</name>
			<value>123</value>
		</customProperties>
		<customProperties bedita:array="array">
			<name>prop2</name>
			<value><![CDATA[[1, 2, 3]]]></value>
		</customProperties>
	</objects>
	<objects bedita:array="array">
		<id>6</id>
		<objectType>custom_type</objectType>
		<title>Custom Title</title>
		<description>Custom Description</description>

		<!-- Custom model properties. -->
		<new-string-property>custom value</new-string-property>
		<new-int-property>12345</new-int-property>
	</objects>

	<relations>
		<attach bedita:array="array">
			<idLeft>4</idLeft>
			<idRight>5</idRight>
			<priority>1</priority>
			<params>
				<param-key-1>1234</param-key-1>
				<param-array-2><![CDATA[["array value 1", "array value 2"]]]></param-array-2>
			</params>
		</attach>

		<seealso bedita:array="array" type="json">
			<idLeft>4</idLeft>
			<idRight>6</idRight>
			<params>
				<key>val</key>
			</params>
		</seealso>

		<!-- This relation has no priority nor parameters: -->
		<custom-relation bedita:array="array">
			<idLeft>6</idLeft>
			<idRight>5</idRight>
		</custom-relation>
	</relations>
</bedita>
```

All `<object>` and `<relations>` sub-tags can have a `type="xml|json"` attribute. If `xml` is specified, the XML-subtree relative to that node will be automatically JSON-ified. If `json`, system will assume that as already JSON-ified, and will perform basic syntax checks and JSON-decoding.
Please note that `type` attribute has a different meaning in `<object>` tag, as it specifies the object-type of the object.

# Operations #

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

#### Media files import ####

Media files path of objects may be absolute URLS (http/https mainly) or relative filesystem paths.
We may define a source media root as import parameter like **sourceMediaRoot** that could also be an http URL (e.g. media Url of another BEdita instance) and have a default value like ```TMP / media-import ```

Relative file paths are assume to be found in **sourceMediaRoot**.

Every file can be imported in two ways:
 1. (default) like in BEdita media upload: path will be changed, to avoid too many files/dirs in same dir, file names become url friendly
 2. files are simply copied preserving relative url from one root to the other (option: 'preservePaths') 

#### Media files export ####

Media files are exported to a **destMediaRoot** that could be an export parameter or a default path like ```TMP / media-export ``` that should be cleaned up at the beginning