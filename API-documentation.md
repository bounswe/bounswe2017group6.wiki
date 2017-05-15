# GET Hospital/Patient/	
Returns all patients without any parameter.
## Resource URL
http://127.0.0.1:8000/hospital/patient/
## Example Request
GET http://127.0.0.1:8000/hospital/patient/
## Example Response
{"patients": [{"name": "qwer", "lastname": "qwerty", "age": 34}, {"name": "rttyu", "lastname": "qwe", "age": 45}, {"name": "kkkkkk", "lastname": "llllll", "age": 34}]}


# Get a department

Get information for a single department.

## Endpoint
    GET /hospital/department/{id}

## Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the department.|

## Response Format

On success, the HTTP status code in the response header is `200` OK and the response
body contains a department object in JSON format. On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"department does not exist"}`

## Example

**request:**

`$ curl -X GET "http://localhost/hospital/department/1"`

**response:**

    {
        "name": "Kulak Burun Bogaz"
    }

# Modify a department

Modify an existing department, in particular change its name.

## Endpoint
    PUT /hospital/department/{id}

## Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the department.|
|----|----|
|QUERY PARAMETER|VALUE|
|----|----|
|name|The new name for the existing department|

## Response Format

On success, the HTTP status code in the response header is `200` OK. On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"department does not exist"}`

## Example

**request:**

`$ curl -X PUT "http://localhost/hospital/department/1" -H "name: Kulak Burun Bogaz"`

**response:**

    {
        "status":"OK", "message":""
    }
