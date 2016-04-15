# RBAC model

Permission system implementation in BEdita4 should follow RBAC
https://en.wikipedia.org/wiki/Role-based_access_control
See also NIST standard http://csrc.nist.gov/groups/SNS/rbac/

[Here](http://csrc.nist.gov/groups/SNS/rbac/faq.html#02) an explanation on using roles instead of groups

# Roles

 * Roles will be stored in a `roles` table
 * Roles are not `objects` - they don't represent a type of content and are not subtyped/extended, they are entities used only to implement permission system
 * Roles may be assigned to Users and viceversa (many to many relation) using `roles_users` table
 
# Permissions

 * Permissions on objects are stored in `object_permissions` - each record represents a **permission** to do an **operation** (or more **operations** using bitwise flags, see below) on an **object** for a given **role**
 * Permission types should change/evolve in time? Should we have a `permission_types` table?
 * Type of operations on an object:
  - read - only some roles may view it  
  - write - only some roles may modify or delete it
  - preview - some roles may have a preview, but not see object details 
 * If permissions are not going to change over time we may use bitwise flags as proposed [here](https://github.com/bedita/bedita/issues/574) - otherwise on `operation` field is necessary
 * Hierarchy: in RBAC roles may have a hierarchical structure where a *subrole* inherits all permissions of its *superrole* - in this case we could force a limited number of levels to avoid complex hierarchies
