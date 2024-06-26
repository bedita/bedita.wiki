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
        // more applications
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
        // more roles here
    ],
    // ....
}
```