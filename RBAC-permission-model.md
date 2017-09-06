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

---

Previous article *Groups and Permissions proposal* by @fquffio

Groups
======

- Groups are stored within the `profiles` table. They are BE objects of type `group` (that can be extended)
- Users (thought as records of the `users` table) are not directly associated to Groups. Their user profiles (BE objects stored in the `profiles` table with a `user_id` foreign key) are related to Groups in their place. This allows user profiles to be related to objects that extend the Group object, and to take advantage of the powerful relations system to handle more complex scenarios.

Permissions
===========

- Any object that has a record in the `profiles` table can be related to another BE object with a relation of type "permission".
- In order to improve efficiency, such relations are not stored in the `object_relations` table just like any other relation. Instead, they are stored in a separate `object_permissions` table.
- Permissions can be associated to Groups or Profiles in the very same fashion. The authorization component will not be able to distinguish the two. The authentication component will be responsible to store in session data a list of IDs of relevant Profiles, Groups or any extension of them that are related by any means to the current user, thus relevant in order to determine their permissions.
- Permissions are handled using bitwise masks as described [here](https://github.com/bedita/bedita/issues/574) (second proposal and following comments). A further "context" flag might be added to provide support for very exotic permission scenarios, even though it would probably add much complexity to both logic and UI.