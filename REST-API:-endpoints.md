# Default endpoints

**WARNING: This is a draft document, endpoints and data structure could likely change. We are still designing some parts of the response.**

A frontend app enabled to consume REST API exposes a set of default endpoints:

* [/auth](#authentication)
 * [Obtain an access token](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#obtain-an-access-token) `POST /auth`
 * [Renew the access token](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#renew-the-access-token) `POST /auth`
 * [Get the updated time to access token expiration](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-the-updated-time-to-access-token-expiration) `GET /auth`
 * [Revoking a refresh token](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#revoking-a-refresh-token-authrefresh_token) `DELETE /auth/:refresh_token`
* [/objects](#objects)
 * [Get an object](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-an-object-objectsname) `GET /objects/:name`
 * [Get a list of publication's descendants](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-publications-descendants-objects) `GET /objects`
 * [Get a list of related objects](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-related-objects-objectsnamefilter_type)
    * [Get a list of children](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-children-objectsnamechildren) `GET /objects/:name/children`
    * [Get a list of children of type sections](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-children-of-type-section-objectsnamesections) `GET /objects/:name/sections`
    * [Get a list of children of type contents](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-children-of-type-contents-objectsnamecontents) `GET /objects/:name/contents`
    * [Get a list of descendants ](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-descendants-objectsnamedescendants) `GET /objects/:name/descendants`
    * [Get a list of siblings](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-siblings-objectsnamesiblings) `GET /objects/:name/siblings`
    * [Get relations count](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-relations-count-objectsnamerelations) `GET /objects/:name/relations`
    * [Get the related objects detail ](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-the-related-objects-detail-objectsnamerelationsrelation_name) `GET /objects/:name/relations/:rel_name`
 * [Get the relation detail ](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-the-relation-detail-objectsnamerelationsrelation_namerelated_id) `GET /objects/:name/relations/:rel_name/:related_id`
 * [Get the child position](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-the-child-position-objectsnamechildrenchild_id)  `GET /objects/:name/children/:child_id`
 * [Create/update an object](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#createupdate-an-object) `POST /objects`
 * [Add/edit relations](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#addedit-relations) `POST /objects/:name/relations/:rel_name`
 * [Edit (replace) relation data between objects](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#edit-replace-relation-data-between-objects) `PUT /objects/:name/relations/:rel_name/:related_id`
 * [Add/edit children](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#addedit-children) `POST /objects/:name/children`
 * [Edit children position](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#edit-children-position) `PUT /objects/:name/children/:child_id`
 * [Delete an object](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#delete-an-object) `DELETE /objects/:name`
 * [Delete a relation between objects](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#delete-a-relation-between-objects) `DELETE /objects/:name/relations/:rel_name/:related_id`
 * [Remove child from a parent](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#remove-child-from-a-parent) `DELETE /objects/:name/children/:child_id`
* [/me](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#user-profile)
 * [Obtain information about authenticated user](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#obtain-information-about-authenticated-user) `GET /me`
* [/poster](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#poster)
 * [Get the image representation of object *:id* as thumbnail url](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-the-image-representation-of-object-id-as-thumbnail-url) `GET /poster/:id`


# Authentication

## endpoint: /auth

It used to retrieve an `access_token` to access protected items, renew `access_token` and remove permissions. The `access_token` is a [Json Web Token](http://jwt.io) ([IETF](https://tools.ietf.org/html/rfc7519)).
More info on authentication [here](https://github.com/bedita/bedita/wiki/REST-API:-Authentication)

**Important**

Because of JWT is digital signed using `'Security.salt'` you should always remember to change it in `app/config/core.php` file:

```php
Configure::write('Security.salt', 'my-security-random-string');
```

It is possible to invalidate all `access_token` released simply changing that value.

### Obtain an access token

**Request type: POST**

Parameters

```json
{
    "username": "test",
    "password": "test",
    "grant_type": "password"
}
```

`grant_type` is optional because it is the default used if no one is passed.

If user is validated the response will contain the JWT, the time to expire (in seconds) and the refresh_token useful to renew the JWT

```json
{
    "api": "auth",
    "data": {
        "access_token": "eyJ0eXAi.....",
        "expires_in": 600,
        "refresh_token": "51a3f718e7abc712e421f64ea497a323aea4e76f"
        },
    "method": "post",
    "params": [ ],
    "url": "https://example.com/api/auth"
}
```

Once you received the access token you have to use it in every request that require authentication. It can be used in HTTP header 

```
Authorization: Bearer eyJ0eXAi.....
``` 

or as query url ```/api/endpoint?access_token=eyJ0eXAi.....```

### Renew the access token

If the access token was expired you need to generate a new one started by refresh token.
*In this case do not pass the expired access token*

**Request type: POST**

Parameters

```json
{
    "grant_type": "refresh_token",
    "refresh_token": "51a3f718e7abc712e421f64ea497a323aea4e76f"
}
```

If refresh token is valid it returns the new access token

```json
{
    "api": "auth",
    "data": {
        "access_token": "rftJasd3.....",
        "expires_in": 600,
        "refresh_token": "51a3f718e7abc712e421f64ea497a323aea4e76f"
        },
    "method": "post",
    "params": [ ],
    "url": "https://example.com/api/auth"
}
```

### Get the updated time to access token expiration

Calling /auth in GET using the access_token return the updated 'expires_in' time.

**Request type: GET**
 
 It returns
 
 ```json
 {
    "api": "auth",
    "data": {
        "access_token": "rftJasd3.....",
        "expires_in": 48
    },
    "method": "get",
    "params": [ ],
    "url": "https://example.com/api/auth"
 }
 ```
 
### Revoking a refresh token /auth/:refresh_token
 
 In order to invalidate an access_token you need to remove it from client and revoke the refresh token
 
 **Request type: DELETE**
 
 If the refresh token is deleted it responds as HTTP 204 No Content.


# Objects

## endpoint: /objects

It used to get a BEdita object or a set of objects.

### Get an object /objects/:name

where *:name* **can be the object id or the object unique name (nickname)**. Note that the response data fields can change depending of BEdita object type exposed so you could see more or less fields respect to example below.

Every object can have relations with other objects. The count of objects related is in `data.object.relations.<relation_name>` where there are `count` (the number of related object) and `url` fields. The `url` is the complete API request url to get the object related, for example https://example.com/api/objects/1/relations/attach

**Request type: GET**

```json
{
    "api": "objects",
    "data": {
        "object": {
            "id": 218932,
            "start_date": "2015-01-08T00:00:00+0100",
            "end_date": null,
            "subject": null,
            "abstract": null,
            "body": "This is the body text",
            "object_type_id": 22,
            "created": "2015-01-30T10:04:49+0100",
            "modified": "2015-05-08T12:59:49+0200",
            "title": "hello world",
            "nickname": "hello-world",
            "description": "the description",
            "valid": true,
            "lang": "eng",
            "rights": "",
            "license": "",
            "creator": "",
            "publisher": "",
            "note": null,
            "comments": "off",
            "publication_date": "2015-01-08T00:00:00+0100",
            "languages": {
                "ita": {
                    "title": "ciao mondo"
                }
            },
            "relations": {
                "attach": {
                    "count": 8,
                    "url": "https://example.com/api/objects/1/relation/attach"
                },
                "seealso": {
                    "count": 2,
                    "url": "https://example.com/api/objects/1/relation/seealso"
                }
            },
            "object_type": "Document",
            "authorized": true,
            "free_access": true,
            "custom_properties": {
                "bookpagenumber": "12",
                "number": "8"
            },
            "geo_tags": [
                {
                    "id": 68799,
                    "object_id": 218932,
                    "latitude": 44.4948179,
                    "longitude": 11.33969,
                    "address": "via Rismondo 2, Bologna",
                    "gmaps_lookats": {
                        "zoom": 16,
                        "mapType": "k",
                        "latitude": 44.4948179,
                        "longitude": 11.33969,
                        "range": 44052.931589613
                    }
                }
            ],
            "tags": [
                {
                    "label": "tag one",
                    "name": "tag-one"
                },
                {
                    "label": "tag two",
                    "name": "tag-two"
                }
            ],
            "categories": [
                {
                    "id": 266,
                    "area_id": null,
                    "label": "category one",
                    "name": "category-one"
                },
                {
                    "id": 323,
                    "area_id": null,
                    "label": "category two",
                    "name": "category-two"
                }
            ]
        }
    },
    "method": "get",
    "params": [],
    "url": "https://example.com/api/objects/218932"
}
```

If *:name* corresponds to a **section** or a **publication** then the response will have `data.object.children` with the total count of children, count of contents, count of sections and the related url.

```json
"children": {
    "count": 14,
    "url": "https://example.com/api/objects/1/children",
    "contents": {
        "count": 12,
        "url": "https://example.com/api/objects/1/contents"
    },
    "sections": {
        "count": 2,
        "url": "https://example.com/api/objects/1/sections"
    }
}
```
### Get a list of publication's descendants /objects

**Request type: GET**

Return a paginated list of objects that are descendants of the frontend publication. The response will be an array of objects as shown below.

### Get a list of related objects /objects/:name/:filter_type

Return a list of objects related to *:name* object using *:filter_type* filter.

*:filter_type* value can be 'ancestors' (not supported yet), 'parents' (not supported yet), 'children', 'descendants', 'siblings', 'contents', 'sections' and 'relations'

The response will usually be an array of objects as:

**Request type: GET**

```json
{
    "api": "objects",
    "data": {
        "objects": [
            {
                "id": 100,
                "title": "my title",
                ...
            },
            {
                "id": 42,
                "title": "other title",
                ...
            },
            ...
        ]
    },
    "method": "get",
    "paging": {
        "page": 1,
        "page_size": 5,
        "page_count": 5,
        "total": 50,
        "total_pages": 10
    },
    "params": [],
    "url": "https://example.com/api/objects/1/children"
}
```

#### Get a list of children /objects/:name/children

It returns the paginated children of object *:name*.

#### Get a list of children of type section /objects/:name/sections

It returns the paginated children of object *:name*. The children are just sections ('section BEdita object type)

#### Get a list of children of type contents /objects/:name/contents

It returns the paginated children of object *:name*. The children are other than sections.

#### Get a list of descendants /objects/:name/descendants

It returns the paginated descendants of object *:name*.

#### Get a list of siblings /objects/:name/siblings

It returns the paginated siblings of object *:name*.

#### Get relations count /objects/:name/relations

It returns a summary of relations information about *:name* object. It show every relation with the count and the url to get the related objects detail.

```json
{
    "api": "objects",
    "data": {
        "attach": {
            "count": 1,
            "url": "https://example.com/api/objects/1/relations/attach"
        },
        "seealso": {
            "count": 2,
            "url": "https://example.com/api/objects/1/relations/seealso"
        }
    },
    "method": "get",
    "params": [],
    "url": "https://example.com/api/objects/1/relations"
}
```

#### Get the related objects detail /objects/:name/relations/:relation_name

It returns the paginated list of objects related by *:relation_name* to *:name* object.

### Get the relation detail /objects/:name/relations/:relation_name/:related_id

**Request type: GET**

It returns the relation *:relation_name* detail from main object *:name* and related object *related_id*

```json
{
  "api": "objects",
  "data": {
    "priority": 3,
    "params": {
      "label": "here the label"
    }
  },
  "method": "get",
  "params": [],
  "url": "https://example.com/api/objects/1/relations/attach/2"
}
```

### Get the child position /objects/:name/children/:child_id

**Request type: GET**

It returns the position (`priority` key) of *:child_id* relative to all children of parent object *:name* 

```json
{
  "api": "objects",
  "data": {
    "priority": 3
  },
  "method": "get",
  "params": [],
  "url": "https://example.com/api/objects/1/children/2"
}
```

## Create/update an object

**Request type: POST**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the object.

Before save objects the frontend app that serve API has to be configured to know what objects can be written

```php
$config['api'] = array(
   ....
    'validation' => array(
        // to save 'document' and 'event' object types 
        'writableObjects' => array('document', 'event')
    )
);
```

**Saving new objects** user has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and **data** from client must contain:
* `object_type` i.e. the object type you want to create
* at least a parent (`parents` key) accessible (with right permission for user authorized) on publication tree or at least a relation (`relations` key) with another object reachable (where *reachable* means an accessible object on tree or related to an accessible object on tree).

Example of valid data from client:

```json
{
    "data": {
        "title": "My title",
        "object_type": "event",
        "description": "bla bla bla",
        "parents": [1, 34, 65],
        "relations": {
            "attach": [
                {
                    "related_id": 12,
                    "params": {
                        "label": "foobar"
                    }
                },
                {
                    "related_id": 23
                }
            ],
            "seealso": [
                {
                    "related_id": 167
                }   
            ]
        },
        "categories": ["name-category-one", "name-category-two"],
        "tags": ["name-tag_one", "name-tag-two"],
        "geo_tags": [
            {
                "title": "geo tag title",
                "address": "via ....",
                "latitude": 43.012,
                "longitude": 10.45
            }
        ],
        "date_items": [
            {
                "start_date": "2015-07-08T15:00:35+0200",
                "end_date": "2015-07-08T15:00:35+0200",
                "days": [0,3,4]
            },
            {
                "start_date": "2015-09-01T15:00:35+0200",
                "end_date": "2015-09-30T15:00:35+0200"
            }
        ]
    }
}
```

dates must be in ISO 8601 format. In case of **success** a **201 Created** HTTP status code is returned with the detail of object created in the response body.

You can use POST also to **update an existent object**. In that case the object `id` has to be passed in "data" object from client and `object_type` can be omitted.

## Add/edit relations

**Request type: POST**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the object.

In order to add or edit relations you can use the endpoint `/objects` as `/objects/:name/relations/:relation_name` where *:name* can be the object id or nickname. and *:relation_name* the relation name.
Relations data must be an array of relation data or an object with relation data if you need to save only one relation (note that it is the same that send an array with only one relation).

* `related_id` is the related object id and is mandatory
* `params` fields depend from relation type (optional)
* `priority`is the position of the relation. Relation with lower priority are shown before (optional)

For example to add/edit attach relations to object with id 3 you can do a request:

``` POST /objects/3/relations/attach```

valid data can be:

```json
{
    "data": [
        {
            "related_id": 15,
            "params": {
                "label": "my label"
            }
        },
        {
            "related_id": 28
        }
    ]
}
```

to create/update a bunch of relations, or

```json
{
    "data": {
        "related_id": 34,
        "priority": 3
    }
}
```

to create/update only one relation.

If  a "relation_name" relation between main object and related object not exists then it is created else it is updated. If at least a relation is created a **201 Created** HTTP status code is sent and an HTTP header **Location** is set with url of [list of related objects](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-relations-count-objectsnamerelations).

The response body will be an array of relation data just saved.

Saving new relations you can pass the `priority` you want to set. If no `priority` is passed it is automatically calculated starting from the max `priority` in the current relation.

## Edit (replace) relation data between objects

**Request type: PUT**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the objects.

In order to edit the relation data between two objects you can use the endpoint `/objects` as `/objects/:name/relations/:relation_name/:related_id` where *:name* can be the object id or nickname, *:relation_name* the relation name and *:related_id* the related object id.
Relations data must be an object with data

* `params` fields depend from relation type
* `priority`is the position of the relation. Relation with lower priority are shown before

At least `params` or `priority` must be defined. If one of these is not passed it will be set to `null`.

So to edit attach relation between object 1 and 2 the request will be

`PUT /objects/1/relations/attach/2`

```json
{
    "data": {
        "priority": 3,
        "params": {
            "label": "new label"
        }
    }
}
```

In case of success the server will respond with a **200 HTTP status code** and the response body will be the same of [Get the relation detail](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-the-relation-detail-objectsnamerelationsrelation_namerelated_id)

## Add/edit children

**Request type: POST**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the object.

In order to add or edit children to a area/section object type you can use the endpoint `/objects` as `/objects/:name/children` where *:name* can be the object id or nickname.
Children data must be an array of child data or an object with child data if you need to save only one child (note that it is the same that send an array with only one child).

* `child_id` is the child object id and is mandatory
* `priority`is the position of the child on the tree

For example to add/edit children to object with id 3 you can do a request:

``` POST /objects/3/children```

valid data can be:

```json
{
    "data": [
        {
            "child_id": 15,
            "priority": 3
        },
        {
            "child_id": 28
        }
    ]
}
```

to create/update a bunch of children, or

```json
{
    "data": {
        "child_id": 34,
        "priority": 3
    }
}
```

to create/update only one child.

If  a "child_id" is a new children for parent object then it is created on tree else it is updated. If at least a new child is created a **201 Created** HTTP status code is sent and an HTTP header **Location** is set with url of [list of children objects](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#get-a-list-of-children-objectsnamechildren).

The response body will be an array of children data just saved.

Saving new children you can pass the `priority` you want to set i.e. the position on the tree. If no `priority` is passed every new children is appended to parent on tree structure.

## Edit children position

**Request type: PUT**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the objects.

In order to edit children position you can use the endpoint `/objects` as `/objects/:name/children/:child_id` where *:name* can be the object id or nickname and *:child_id* is the children object id.
Data passed must contain `priority` field that is the position of child you want to update.

For example to edit the position of child with id 2 of parent with id 1:

```PUT /objects/1/children/2```

```json
{
    "data": {
        "priority": 5
    }
}
```

## Delete an object

**Request type: DELETE**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the object.

To delete an object has to be used the endpoint `/objects/:name` where *:name* can be the object id or nickname.

If the object is deleted successfully a *204 No Content* HTTP status code is sent. Further requests to delete the same object will return a *404 Not Found* HTTP status code.

## Delete a relation between objects

**Request type: DELETE**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the object.

In order to delete an existent relation between two objects you can use the endpoint `/objects/:name/relations/:rel_name/:related_id` where *:name* is the object id or nickname, *:rel_name* is the relation name between objects and *:related_id* is the object id related to object *:name*.

If the relation is succesfully deleted *204 No Content* HTTP status code is sent. Further requests to delete the same relation will return a *404 Not Found* HTTP status code.

## Remove child from a parent

**Request type: DELETE**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication) and has to have the permission to access to the object.

To remove an existent child of an object the endpoint `/objects/:name/children/:child_id` can be used, where *:name* is the object id or nickname of parent and *:child_id* is id of the child object. Note that the child will be only removed from parent's tree but it continue to exist. 

If *:child_id* is succesfully removed from *:name* children a **204 No Content** HTTP status code is sent. Further requests to remove the same child will return a **404 Not Found** HTTP status code.

# User profile

## endpoint: /me

### Obtain information about authenticated user

**Request type: GET**

**Conditions:** User has to be [authenticated](https://github.com/bedita/bedita/wiki/REST-API:-endpoints#authentication)

Return information about current authenticated user

# Poster

## endpoint: /poster/:id

### Get the image representation as thumbnail url of object *:id*

**Request type: GET**

Return the thumbnail url of an image representation of the object *:id*. The thumbnail returned depends from the object type of *:id* and from its relations, in particular:

1. if object *:id* has a 'poster' relation with an image object then it returns a thumbnail of that image
2.else if the object is an image object then it returns a thumbnail of the object
3. else if the object has an 'attach' relation with an image object then it returns a thumbnail of that image

The response will be

```json
{
  "api": "poster",
  "data": {
    "id": 5,
    "uri": "http://media.server/path/to/thumb/thumbnail.jpg"
  },
  "method": "get",
  "params": [],
  "url": "https://example.com/api/poster/5"
}
```

**Query Url Parameters** 

* `width` the thumbnail width
* `height` the thumbnail height