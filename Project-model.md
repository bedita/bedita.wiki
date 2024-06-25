# Introduction

BEdita modelling data can be stored in `project_model.json` file. It's a special file that can define applications, objects, properties, relations, and other BEdita entities.

## Export

You can export a BEdita model to a `project_model.json` via BEdita Manager: in Modelling module, press "Export" button. 

## Update BEdita instance

When you have a `project_model.json` file, you can update your BEdita instance using the `project_model` shell command.

```bash
$ bin/cake project_model
```

You can use the option "--delete" to remove data not present in the `project_model.json` file. The system will ask you to confirm the deletion.
