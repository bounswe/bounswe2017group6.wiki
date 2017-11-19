# About
API is currently running. You may reach from [here](http://34.209.230.231:8000).

Address: http://34.209.230.231:8000

For the endpoints that require authentication, you must add followings to the header of your requests.

`Authorization: Bearer <token>`

For more details, please search the _Bearer Authentication_.

Example requests are given on the following pages.

- [User Related Endpoints](https://documenter.getpostman.com/view/3174408/user/7E8hw2L)
- [Component Related Endpoints](https://documenter.getpostman.com/view/3174408/component/77pXfNz)
- [Content Type Related Endpoints](https://documenter.getpostman.com/view/3174408/content-type/7E8hw2M)
- [Content Related Endpoints](https://documenter.getpostman.com/view/3174408/content/7E8hw2N)
- [Group Related Endpoints](https://documenter.getpostman.com/view/3174408/group/7E8hw2P)
- [Comment&Vote Related Endpoints](https://documenter.getpostman.com/view/3174408/comment-and-vote/7E8hvwu)
- [Tag Related Endpoints](https://documenter.getpostman.com/view/3174408/tags/7E8hw2Q)

----------------------------------------------------------------------------------------

## Components & Contents
In order to make it clear, let's take a look at our data structure for the custom template. We have a 3 different tables to store custom content types and contents.
- ContentType: This table stores content types, it has an array field inside and it stores the names of the components in any desired order. According to those array field, we will store components and contents. Let say, if a content X has a content type Y than orders of the components of X must be in the order of components of Y.
- Content: This table stores the content, it has many-to-many-relation between components. It has a content-type as well.
- Component: This table stores the components of contents. It will be inherited to provide components with different functionality. It basically has an id, order, component_type, type_data. id, order and component_type fields are same for any type of component. However, type_data field will be changed from type to type. When you are creating, updating or retrieving a component object you don't need to worry about different component types and their contents you just need to specify their content inside the type_data field(for more details please see the /component endpoint).

## /component/:id
Provides GET, POST (PUT, DELETE !!NOT YET!!) functionality for Content model.

### Resource URL
http://34.209.230.231:8000/component/:id

### Fields
- id: Text field.
- component_type: must be one of the "text", "longtext", "number", "datetime", "video".
- order: order of component in the corresponding content
- type_data: this field is actually a dictionary that stores required value with the key of "data". This value may vary between component_types.
  - lets take a look at type_data. type_data = {"data":value}. 
    - For text and longtext, value must be string.
    - For number, value must be number(real or integer).
    - For datetime, value must be timestamp.
    - For video, value must be url.

### Example Request
GET http://34.209.230.231:8000/component/25

### Example Response
`
{
    "id": 25,
    "component_type": "number",
    "order": 3,
    "type_data": {
        "id": 3,
        "data": "3.00000"
    }
}`,

GET http://34.209.230.231:8000/component/26

### Example Response

`{
    "id": 26,
    "component_type": "video",
    "order": 4,
    "type_data": {
        "id": 3,
        "data": "http://www.google.com"
    }
}`,
-------------------------------------------------------------------------------------


## /content/:id
Provides GET, POST (PUT, DELETE !!NOT YET!!) functionality for Content model.

### Resource URL
http://34.209.230.231:8000/content/:id

### Fields
- id: Text field.
- content_type: Serialized object of ContentType (see /content-type/:id endpoint for details)
- created_date: 
- modified_date:
- components: List of serialized component objects. (see /component/:id endpoint for details)
- owner: Serialized user object (see /user/:id endpoint for details)

### Example Request
GET http://34.209.230.231:8000/content/25

### Example Response
`{
    "id": 25,
    "content_type": {
        "id": 1,
        "name": "TestPost",
        "components": [
            "text",
            "longtext",
            "number",
            "video"
        ]
    },
    "created_date": "2017-11-15T16:43:08.444240+03:00",
    "modified_date": "2017-11-15T16:43:08.444270+03:00",
    "owner": {
        "url": "http://127.0.0.1:8000/users/1/",
        "id": 1,
        "username": "admin",
        "email": "admin@interesthub.com"
    },
    "owner_id": 1,
    "content_type_id": 1,
    "components": [
        {
            "id": 23,
            "component_type": "text",
            "order": 1,
            "type_data": {
                "id": 5,
                "data": "text"
            }
        },
        {
            "id": 24,
            "component_type": "longtext",
            "order": 2,
            "type_data": {
                "id": 3,
                "data": "long text"
            }
        },
        {
            "id": 25,
            "component_type": "number",
            "order": 3,
            "type_data": {
                "id": 3,
                "data": "3.00000"
            }
        },
        {
            "id": 26,
            "component_type": "video",
            "order": 4,
            "type_data": {
                "id": 3,
                "data": "http://www.google.com"
            }
        }
    ]
}`

-------------------------------------------------------------------------------------


## /content-type/:id
Provides GET, POST, PUT, DELETE functionality for Content model.

### Resource URL
http://34.209.230.231:8000/content-type/:id

### Fields
- id: 
- name: 
- components: 

### Example Request
GET http://34.209.230.231:8000/content-type/1

### Example Response
`{
    "id": 1,
    "name": "Post",
    "components": [
        "text",
        "video",
        "image",
    ]
}`

-------------------------------------------------------------------------------------


## /group-contents/:id
This endpoint is almost same with /content/:id (please see there for details).
Provides GET, POST functionality for Content model in specified group.

### Resource URL
http://34.209.230.231:8000/group-contents/:id

### GET
Returns serialized content objects which are posted to interested group with id of (:id).

#### Example Request
GET http://34.209.230.231:8000/group-contents/1

#### Example Response
`[
    {
        "id": 1,
        "content_type": {
            "id": 1,
            "name": "Post",
            "components": [
                "\"1\"",
                "\"2\""
            ]
        },
        "created_date": "2017-10-28T23:59:12.256223+03:00",
        "modified_date": "2017-10-29T00:58:27.425983+03:00",
        "components": [
            {
                "id": 2,
                "component_type": "image",
                "order": 1,
                "small_text": null,
                "long_text": "",
                "url": "http://www.some.com/video"
            }
        ],
        "owner": {
            "url": "http://127.0.0.1:8000/users/1/",
            "id": 1,
            "username": "admin",
            "email": "admin@interesthub.com"
        }
    },
    {
        "id": 8,
        "content_type": {
            "id": 1,
            "name": "Post",
            "components": [
                "\"1\"",
                "\"2\""
            ]
        },
        "created_date": "2017-10-29T03:36:39.653989+03:00",
        "modified_date": "2017-10-29T03:36:39.654024+03:00",
        "components": [
            {
                "id": 8,
                "component_type": "image",
                "order": 1,
                "small_text": null,
                "long_text": "",
                "url": "http://www.some.com/video"
            }
        ],
        "owner": {
            "url": "http://127.0.0.1:8000/users/1/",
            "id": 1,
            "username": "admin",
            "email": "admin@interesthub.com"
        }
    },
]`

### POST
It expects required information for content creation or update. If the given content exists then this requests adds the relation between group and content, otherwise, it creates content with given information and adds the relation between group and that content.

#### Fields

#### Example Request
POST http://34.209.230.231:8000/group-contents/1

Data:
`{
    "owner_id": 1,
    "content_type_id": 1,
    "components": [
        {
            "component_type": "image",
            "order": 1,
            "small_text": null,
            "long_text": "",
            "url": "http://www.some.com/video"
        }
    ]
}`

#### Example Response
`{
    "id": 10,
    "content_type": {
        "id": 1,
        "name": "Post",
        "components": [
            "\"1\"",
            "\"2\""
        ]
    },
    "created_date": "2017-10-29T04:01:44.330208+03:00",
    "modified_date": "2017-10-29T04:01:44.330245+03:00",
    "components": [
        {
            "id": 10,
            "component_type": "image",
            "order": 1,
            "small_text": null,
            "long_text": "",
            "url": "http://www.some.com/video"
        }
    ],
    "owner": {
        "url": "http://127.0.0.1:8000/users/1/",
        "id": 1,
        "username": "admin",
        "email": "admin@interesthub.com"
    }
}`

-------------------------------------------------------------------------------------


## /group-ctypes/:id
Provides GET, POST functionality for ContentType model in specified group.

### Resource URL
http://34.209.230.231:8000/group-ctypes/:id

### GET
Returns serialized content type objects which are created in the interested group with id of (:id).

#### Example Request
GET http://34.209.230.231:8000/group-ctypes/1

#### Example Response
`[
    {
        "id": 1,
        "name": "Post",
        "components": [
            "text",
            "video",
            "image",
        ]
    }
]`

### POST (UPDATE REQUIRES)
It expects required information for content type creation or update. If the given content type exists then this requests adds the relation between group and content, otherwise, it creates content with given information and adds the relation between group and that content.

#### Fields

#### Example Request
POST http://34.209.230.231:8000/group-contents/1

Data:
`{
    "owner_id": 1,
    "content_type_id": 1,
    "components": [
        {
            "component_type": "image",
            "order": 1,
            "small_text": null,
            "long_text": "",
            "url": "http://www.some.com/video"
        }
    ]
}`

#### Example Response
`{
    "id": 10,
    "content_type": {
        "id": 1,
        "name": "Post",
        "components": [
            "\"1\"",
            "\"2\""
        ]
    },
    "created_date": "2017-10-29T04:01:44.330208+03:00",
    "modified_date": "2017-10-29T04:01:44.330245+03:00",
    "components": [
        {
            "id": 10,
            "component_type": "image",
            "order": 1,
            "small_text": null,
            "long_text": "",
            "url": "http://www.some.com/video"
        }
    ],
    "owner": {
        "url": "http://127.0.0.1:8000/users/1/",
        "id": 1,
        "username": "admin",
        "email": "admin@interesthub.com"
    }
}`

