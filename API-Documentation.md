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