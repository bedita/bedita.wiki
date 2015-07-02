# Naming enhancements

## Models

_bad_ names, look at http://api.bedita.net/

 * BEFile / b_e_file  => File (use namespace)
 * BEObject / b_e_object => Object (use namespace)
 * ShortNews / short_news => News
 * Area / Publication => same as _new Section_, Publication root of a frontend
 * Section => Folder, Branch, Node
 * BEAppModel, BEAppObjectModel, BeditaObjectModel.... ??? ehhh???


### Unused / deprecated

 * ---Alias .... do we need it?---
 * ---BannedIp / banned_ip - never used---
 * Content ??
 * FaqQuestion (???) - removed
 

### Enhancements
 * LangText => Translation object
 * mail_group_card => use relation
 * UserProperty, ObjectUser => remove? Do users and groups extend objects?


## Components
 * Be.... use namespace
 * Blip, Vimeo, Youtube... should be addons?


## Controllers
 * AreasController


## Exceptions
 * BEditaFileExistException or BeditaForbiddenException ?? (use namespace)


## Session data

 * BEAuthUser => user ? currentUser ? loggedUser ?

***

# Engine

Should we switch to Postgres?

https://www.wikivs.com/wiki/MySQL_vs_PostgreSQL

And what about NoSQL?

https://www.digitalocean.com/community/tutorials/understanding-sql-and-nosql-databases-and-different-database-models

Cake3 support?

# Schema

## Tables

### Unused / deprecated
 * contents => merge into objects ?
 * section_types
 * banned_ips

### Enhancements
 * areas, sections => folders?
 * permission_modules ? (if modules are objects...)
 * groups_users ? (if users and groups are objects...)
 * mail_group_cards, mail_group_messages => use relations
 * object_users, user_properties ? (if users and groups are objects...)

## Fields

### objects 
 * id
 * object_type_id => type name instead?
 * status 
 * created 	
 * modified 	
 * title => should not be empty, [no title] should be a view property
 * nickname => uname? name? unique_name?
 * description
 * valid => never used, thrashcan? active?
 * lang 
 * ip_created => are we using it?
 * user_created 	
 * user_modified 	
 * rights, license creator publisher => rarely used, serialized json params ??	
 * note => used for many  - params ?
 * fixed => ???	
 * comments => drop ???

### contents
 * merge in objects?

### users
 * merge with cards?

### groups
 * is an object?

###trees
 * use relations?

### desing issues

Object model for every item? 
What is an object, what is not and why?

Relationship model for trees, categories, tags, annotations... ?? 
What is not a relationship and why?

Relationship features and enhancements:
 * ordering, priority
 * flexible parameters, json
 * avoid current duplications
 * path information? like current *trees*
 * creation/modification date?
 * versioning information? (maybe not...)