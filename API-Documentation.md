# About
API is currently running. You may reach from [here](http://34.209.230.231:8000).

Address: http://34.209.230.231:8000

# Endpoints
## /dummy/:id
Provides GET, POST, PUT, DELETE functionality for DummyText model.

### Resource URL
http://34.209.230.231:8000/dummy/:id
Note: `:id` is optional, it is required for PUT and DELETE. If you would like to retrieve an element with given id then it is also required. However, for POST (creating an element) and retrieving all elements (GET) it is not needed.

### Fields
- text: Text field.
- id: Identifier of that text.

### Example Request
GET http://34.209.230.231:8000/dummy/

### Example Response
`[
    {
        "id": 1,
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit"
    },
    {
        "id": 2,
        "text": "Dummy text"
    }
]`
----------------------------------------------------------------------------------------

## /component/:id
Provides GET, POST, PUT, DELETE functionality for Content model.

### Resource URL
http://34.209.230.231:8000/component/:id

### Fields
- id: Text field.
- component_type: 
- order: 
- small_text:
- long_text: 
- url: 

### Example Request
GET http://34.209.230.231:8000/component/1

### Example Response
`
{
    "id": 1,
    "component_type": "text",
    "order": 1,
    "small_text": null,
    "long_text": "Lorem ipsum dolor sit amet",
    "url": null
}`

-------------------------------------------------------------------------------------


## /content/:id
Provides GET, POST, PUT, DELETE functionality for Content model.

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
GET http://34.209.230.231:8000/content/1

### Example Response
`{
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
        "email": "admin@interesthub.com",
    }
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

