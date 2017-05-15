# Endpoints
## /hospital/patient/
### GET
Returns all patients without any parameter.
#### Resource URL
http://34.208.111.47:8080/hospital/patient/
#### Example Request
GET http://127.0.0.1:8000/hospital/patient/
#### Example Response
`
{"patients": [{"name": "qwer", "lastname": "qwerty", "age": 34}, {"name": "rttyu", "lastname": "qwe", "age": 45}, {"name": "kkkkkk", "lastname": "llllll", "age": 34}]}
`
### POST
#### Resource URL
#### Example Request
#### Example Response

## /hospital/patient:id

### GET
Get information about a single patient.
#### Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the patient.|
#### Resource URL
http://34.208.111.47:8080/hospital/patient/{id}

#### Example Request
request: `$ curl -X GET 127.0.0.1:8000/hospital/patient/1/`

#### Example Response
`
{"name": "qwer", "lastname": "qwerty", "age": 34}'
`
### PUT
Modify an existing patient, in particular change its fields such as name, age or lastname.
#### Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the patient.|
#### Resource URL
http://34.208.111.47:8080/hospital/patient/{id}

#### Example Request
`$ curl -X PUT 34.208.111.47:8080/hospital/patient/1/ -d '{"name": "Shauna", "lastname":"Vayne", "Age":18 }'`

#### Example Response
`
{"status": "OK", "message": ""}'
`

### DELETE
#### Resource URL
#### Example Request
#### Example Response

## /hospital/doctor/

### GET
#### Resource URL
#### Example Request
#### Example Response

### POST
#### Resource URL
#### Example Request
#### Example Response

## /hospital/doctor/:id

### GET
Get information for a single doctor.
#### Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the doctor.|
#### Resource URL
http://34.208.111.47:8080/hospital/doctor/{id}

#### Example Request
request: `$ curl -X GET 34.208.111.47:8080/hospital/doctor/1/`

#### Example Response
`
{"name": "Deniz", "lastname": "Yilmaz", "age": 38}'
`

### PUT
Modify an existing doctor, in particular change its fields such as name, age.
#### Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the department.|
#### Resource URL
http://34.208.111.47:8080/hospital/doctor/{id}

#### Example Request
`$ curl -X PUT 34.208.111.47:8080/hospital/doctor/1/ -d '{"name": "Firat", "lastname":"Tekin", "Age":30 }'`

#### Example Response
`
{"status": "OK", "message": ""}'
`

### DELETE

Deletes a doctor in given id.

## Endpoint
    DELETE /hospital/doctor/{id}

## Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the doctor.|

#### Resource URL
http://34.208.111.47:8080/hospital/doctor/{id}

## Response Format

On success, the HTTP status code in the response header is `200` OK and the response
body contains a doctor object in JSON format. On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"doctor does not exist"}`

## Example

`$ curl -X DELETE 34.208.111.47:8080/hospital/doctor/1/ -d '{"name": "Deniz Yılmaz"}'`

response:

    {
        "status":"OK", "message":""
    }


## /hospital/department/

### GET
#### Resource URL
#### Example Request
#### Example Response

## /hospital/department/:id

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

request: `$ curl -X GET 127.0.0.1:8000/hospital/department/1/`

response:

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

|QUERY PARAMETER|VALUE|
|----|----|
|name|The new name for the existing department|

## Response Format

On success, the HTTP status code in the response header is `200` OK and the response
body contains a department object in JSON format. On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"department does not exist"}`

## Example

request: `$ curl -X PUT localhost:8000/hospital/department/1/ -d '{"name": "Kulak Burun Bogaz"}'`

response:

    {
        "status":"OK", "message":""
    }

# Delete a department

Deletes a department in given id.

## Endpoint
    DELETE /hospital/department/{id}

## Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the department.|

#### Resource URL
http://34.208.111.47:8080/hospital/department/{id}

## Response Format

On success, the HTTP status code in the response header is `200` OK and the response
body contains a department object in JSON format. On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"department does not exist"}`

## Example

`$ curl -X DELETE 34.208.111.47:8080/hospital/department/3/ -d '{"name": "Dahiliye"}'`

response:

    {
        "status":"OK", "message":""
    }


## /hospital/rendezvous/

### GET
#### Resource URL
#### Example Request
#### Example Response

### POST
#### Resource URL
#### Example Request
#### Example Response

## /hospital/rendezvous/:id

### GET
#### Resource URL
#### Example Request
#### Example Response

### DELETE
#### Resource URL
#### Example Request
#### Example Response

# GET Hospital/Patient/	
Returns all patients without any parameter.
## Resource URL
http://127.0.0.1:8000/hospital/patient/
## Example Request
GET http://127.0.0.1:8000/hospital/patient/
## Example Response
{"patients": [{"name": "qwer", "lastname": "qwerty", "age": 34}, {"name": "rttyu", "lastname": "qwe", "age": 45}, {"name": "kkkkkk", "lastname": "llllll", "age": 34}]}

# Delete a doctor

Deletes a doctor in given id.

## Endpoint
    DELETE /hospital/doctor/{id}

## Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the doctor.|

## Response Format

On success, the HTTP status code in the response header is `200` OK and the response
body contains a doctor object in JSON format. On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"doctor does not exist"}`

## Example

request: `$ curl -X DELETE localhost:8000/hospital/doctor_single/1/ -d '{"name": "Deniz Yılmaz"}'`

response:

    {
        "status":"OK", "message":""
    }



# Get a rendezvous

Get information for a single rendezvous.

## Endpoint
    GET /hospital/rendezvous/{id}

## Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the rendezvous.|

## Response Format

On success, the HTTP status code in the response header is `200` OK and the response
body contains a department object in JSON format. Example :

`{"Patient": "qwer qwerty", "Time": "2017-05-08 21:49:24.362765+00:00", "Doctor Name": "Deniz Yilmaz"}`

On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"rendezvous does not exist"}`

## Example

Request: `$ curl -X GET "http://localhost:8000/hospital/rendezvous/3"`

Response `{"Patient": "qwer qwerty", "Doctor Name": "Kazim Kazim", "Time": "2017-04-23 22:07:39.117858+00:00"}`


# POST  rendezvous

Post rendezvous information and send a rendezvous to the database

## Endpoint
    POST /hospital/rendezvous/

## Request Parameters
|PATH PARAMETER|VALUE|
|----|----|
|id|The id for the rendezvous.|

|QUERY PARAMETER|VALUE|
|----|----|
|doctor_id|The id of relevant doctor|
|patient_id|The id of relevant patient|

## Response Format

On success, the HTTP status code in the response header is `200` OK and the response
body contains a department object in JSON format. Example :

`{"status":"OK", "message":"rendezvous added"}`

On error, the header status code is
an error code and the response body contains the following JSON object:

`{"status":"FAIL", "message":"wrong data format"}`

## Example

Request: `$ curl --data "doctor_id="3"&patient_id=3" POST "http://localhost:8000/hospital/rendezvous"`

Response `{"status":"OK", "message":"rendezvous added"}`