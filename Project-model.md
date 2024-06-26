BEdita modelling data can be stored in `project_model.json` file. It's a special file that can define applications, objects, properties, relations, and other BEdita entities.

# Export

You can export a BEdita model to a `project_model.json` via BEdita Manager: in Modelling module, press "Export" button. 

# Update BEdita instance

When you have a `project_model.json` file, you can update your BEdita instance using the `project_model` shell command.

```bash
$ bin/cake project_model
```

You can use the option "--delete" to remove data not present in the `project_model.json` file. The system will ask you to confirm the deletion.

# A project_model file example

Below you can find a valid JSON file for `project_model`. Please remove every comment before using this file as a reference on your project. This example is useful to know which type of data can be used. Anyway, it is recommended to always start editing a previously exported `project_model` file.

```json
{
    "applications": [
        {
            "name": "app-1",
            "description": "API for app-1",
            "enabled": true
        },
    ],
    "roles": [
        {
            "name": "admin",
            "description": "Administrators role"
        },
        {
            "name": "editor",
            "description": "Editors role"
        },
    ],
    "property_types": [
        {
            // beware that currently property name cannot contain the "-" char
            "name": "admission_type",
            "params": {
                "type": "string",
                "enum": [
                    "false",
                    "free",
                    "paid"
                ]
            }
        },
        {
            "name": "open_at_night",
            "params": {
                "type": "boolean"
            }
        },
        {
            "name": "opening_hours",
            "params": {
                "type": "object",
                "properties": {
                    "sunday": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "open": {
                                    "type": "string"
                                },
                                "close": {
                                    "type": "string"
                                },
                                "id": {
                                    "type": "string"
                                },
                                "isOpen": {
                                    "type": "boolean"
                                }
                            }
                        }
                    },
                    "monday": {
                        // ....
                    },
                    // ....
                }
            }
        },
        {
            "name": "position",
            "params": {
                "type": "number",
                "enum": [
                    0,
                    50,
                    100
                ]
            }
        }
    ],
    "object_types": [
        {
            "is_abstract": false,
            "singular": "event",
            "name": "events",
            "description": "Event model",
            "associations": [
                "Categories",
                "Tags"
            ],
            "hidden": null,
            "enabled": true,
            "translation_rules": null,
            "is_translatable": true,
            "table": "Events",
            "parent_name": "objects"
        },
        {
            "is_abstract": false,
            "singular": "library",
            "name": "libraries",
            "description": "The library object type",
            "associations": [
                "Categories",
                "Tags"
            ],
            "hidden": null,
            "enabled": true,
            "translation_rules": null,
            "is_translatable": true,
            "table": "Libraries",
            "parent_name": "objects"
        },
    ],
    "relations": [
        {
            "name": "see_also",
            "label": "See also",
            "inverse_name": "see_also",
            "inverse_label": "See also",
            "description": "For more details about Item see also other item",
            "left": [
                "libraries"
            ],
            "right": [
                "events",
            ]
        },
    ],
    "properties": [
        {
            "name": "paid_admission",
            "description": null,
            "is_nullable": true,
            "read_only": false,
            "object": "events",
            "property": "admission_type"
        },
        {
            "name": "night",
            "description": null,
            "is_nullable": true,
            "read_only": false,
            "object": "events",
            "property": "open_at_night"
        },
        {
            "name": "hours",
            "description": null,
            "is_nullable": true,
            "read_only": false,
            "object": "libraries",
            "property": "opening_hours"
        },
    ],
    "categories": [
        {
            "name": "Arti visive",
            "label": "Arti visive",
            "enabled": true,
            "object": "events",
            "parent": null
        },
    ]
}
```