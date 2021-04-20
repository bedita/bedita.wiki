From BEdita 4.2 a YAML format has been introduced to handle the most important resources changes via migrations.

Typical scenario: via plugin migration we want to introduce a new object type or change existing relations or properties.

These actions can be performed now this way:
 * you can `bake` a new migration using `bin/cake bake resources_migration MyMigration -p MyPlugin` (see https://github.com/bedita/dev-tools/pull/8)
 * a new `.php` and `.yml` files are created in our plugin `config/Migrations` folder
 * editing the `.yml` file (see below) we can add our modeling update in the migration chain
 * calling this migration in any environment (development, test, production) we can apply this change


***

 # YAML structure

Resources data are represented in a multi-level dictionary format.
On the first level we have the actions to be performed, possible values are:
* **create** - new resources are created, same are removed in migration rollback
* **update** - selected resources are updated
* **remove** - selected resources are removed, same resources are created again in rollback
* **restore** - invoked as **update** in a rollback, reverse action for **update** is not automatic, we have to define a restore action (if we want)

On the second level we have the resource type we want to `create/update/remove` where we have tow main categories:
* object model resources => `object_types`, `relations`, `property_types` and `properties`
* other internal resources => `applications`, `config`, `auth_providers` and `roles`

On the third level we have a list of items for the resource type with we are changing, items list have usually a unique `name` but other attributes will be different from type to type.

## YAML modeling example

In this example new object types, relations, property types and properties are created.

```yaml
create:

  # Object Types
  object_types:
      # `name`, `singular` are mandatory, other fields are optional
    - name: foos
      singular: foo
      description: Foo object type
      plugin: MyPlugin  # default `BEdita/Core`
      model: Foos # default `Objects`
      # list of properties that should not be displayed in a response, default `[]`
      hidden:
        - body
        - publish_start
        - publish_end
      # is type enabled? default true
      enabled: 1

  # Relations   
  relations:
      # `name`, `inverse_name`, `left` and `right` are mandatory, other fields are optional
    - name: attach
      label: Attach
      inverse_name: attached_to
      inverse_label: "Attached To"
      description: "Attach relation"
      # optional relation parameters
      params:
        # definitions, type and $schema not necessary, default values used automatically
        # definitions: {}, $schema: 'http://json-schema.org/draft-06/schema#', type: object
        properties:
          type: 
            type: string
            description: 'The attach type'
      # list of object types on the relation's left side
      left:
        - documents
        - foos
      # list of object types on the relation's right side
      right:
        - files
        - images
  

  # Property Types
  property_types:
      # `name` and `params` are mandatory
    - name: mobile_os
      params:
        type: string
        enum:
          - ios
          - android

  # Properties
  properties:
      # `name`, `object` and `property` are mandatory
    - name: foo_text   # MUST be unique for its object type
      object: foos # object types name
      # property type name, you may use
      #  - predefined core types like: boolean, date, datetime, email, integer, json, number, string, text, text_plain, url
      #  - custom types defined in this project like `mobile_os` above
      property: text 
      description: "an interesting text on foos"

    - name: mobile_os
      object: foos
      # use custom property type above
      property: mobile_os

    - name: foo_int
      object: foos
      property: integer
      # optional parameters used to define a new column to define this property
      is_column: true # default false, if true a new table column is created
      # optional column attributes to add to column metadata
      column_attributes: 
        default: null
        signed: false

    - name: enum_field
      object: foos
      property: enum
      description: my enum type
      is_column: true
      column_attributes:
        values:
          - a
          - b
          - c
          - d
          - e
        default: 'c'


```
 


 