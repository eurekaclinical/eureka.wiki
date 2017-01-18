The page documents the REST API calls for the Eureka! Services layer.

## User role information

### GET /api/protected/roles/{id}
Gets the role with the specified numerical id, or a 404 (NOT FOUND) status code if no role exists with the specified id.
Returns the corresponding role.
Must be an admin user.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/roles/1
#### Return: 
{"id":1,"name":"researcher"}

### GET /api/protected/roles
Gets a list of all roles.
Must be an admin user.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/roles
#### Return: 
[{"id":1,"name":"researcher"},{"id":2,"name":"admin"}]

## Job information

### POST /api/protected/jobs
Submits a job. If successful, returns URL representing the job.

### GET /api/protected/jobs/{id}
Gets the job with the specified numerical unique id.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/jobs/1
#### Return: 
{"id":1,"startTimestamp":1483992452240,"sourceConfigId":"Spreadsheet","destinationId":"Load into i2b2 on localhost with Eureka ontology","username":"superuser","status":"COMPLETED","jobEvents":[{"id":1,"status":"STARTED","exceptionStackTrace":null,"timeStamp":1483992452303,"message":"Processing started"},{"id":2,"status":"COMPLETED","exceptionStackTrace":null,"timeStamp":1483992511412,"message":"Processing completed without error"}],"links":[],"getStatisticsSupported":false,"finishTimestamp":1483992511412}

### GET /api/protected/jobs[?order=asc|desc]
Gets all jobs for the current user.
Optionally, specify whether jobs will be returned in ascending or descending order.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/jobs?order=desc
#### Return: 
[{"id":2,"startTimestamp":1483992674788,"sourceConfigId":"Spreadsheet","destinationId":"Load into i2b2 on localhost with Eureka ontology","username":"superuser","status":"COMPLETED","jobEvents":[{"id":3,"status":"STARTED","exceptionStackTrace":null,"timeStamp":1483992674792,"message":"Processing started"},{"id":4,"status":"COMPLETED","exceptionStackTrace":null,"timeStamp":1483992752190,"message":"Processing completed without error"}],"links":[],"getStatisticsSupported":false,"finishTimestamp":1483992752190},{"id":1,"startTimestamp":1483992452240,"sourceConfigId":"Spreadsheet","destinationId":"Load into i2b2 on localhost with Eureka ontology","username":"superuser","status":"COMPLETED","jobEvents":[{"id":1,"status":"STARTED","exceptionStackTrace":null,"timeStamp":1483992452303,"message":"Processing started"},{"id":2,"status":"COMPLETED","exceptionStackTrace":null,"timeStamp":1483992511412,"message":"Processing completed without error"}],"links":[],"getStatisticsSupported":false,"finishTimestamp":1483992511412}]

### GET /api/protected/jobs/status?jobId=jobId&userId=userId&state=foo&from=bar&to=baz
Gets all jobs for the current user, optionally filtered by job id, user id, state and/or date range (from date, to date).

### GET /api/protected/jobs/{jobId}/stats/{key}
Gets summary statistics for the specified job.

### GET /api/protected/jobs/latest
Gets the latest submitted job for the user.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/jobs/latest
#### Return: 
[{"id":2,"startTimestamp":1483992674788,"sourceConfigId":"Spreadsheet","destinationId":"Load into i2b2 on localhost with Eureka ontology","username":"superuser","status":"COMPLETED","jobEvents":[{"id":3,"status":"STARTED","exceptionStackTrace":null,"timeStamp":1483992674792,"message":"Processing started"},{"id":4,"status":"COMPLETED","exceptionStackTrace":null,"timeStamp":1483992752190,"message":"Processing completed without error"}],"links":[],"getStatisticsSupported":false,"finishTimestamp":1483992752190}]

## File uploads

### POST /protected/file/upload/{sourceConfigId}/{sourceId}
Submit a multipart form containing a file with form parameter name file for source config with the specified unique name (sourceConfigId). The sourceId is a source config-specific identifier for the file.

## Destinations

### GET /api/protected/destinations[?type=[I2B2,COHORT,PATIENT_SET_SENDER]
Gets all data destinations visible to the current user.  Optionally, filter the returned destinations by type (I2B2=i2b2 database destination, COHORT=cohort specified in the cohorts screens, PATIENT_SET_SENDER=patient set sender for the i2b2 patient set sender plugin).
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/destinations?type=I2B2
#### Return: 
[{"type":"I2B2","id":1,"name":"Load into i2b2 on localhost with Eureka ontology","description":null,"phenotypeFields":null,"links":[],"ownerUserId":1,"read":true,"write":true,"execute":true,"getStatisticsSupported":true,"jobConceptListSupported":true,"requiredConcepts":["Encounter"],"created_at":1430774820000,"updated_at":1430774820000}]

### GET /api/protected/destinations/{id}
Gets the data destination with the specified unique name (id), if it is visible to the current user.

### POST /api/protected/destinations
Create a new data destination.
Returns nothing.

### PUT /api/protected/destinations
Updates an existing data destination
Returns nothing.

### DELETE /api/protected/destinations/{id}
Deletes the data destination with the specified unique numerical id.
Returns nothing.

## Frequency types

### GET /api/protected/frequencytypes
Returns a list of possible frequency types in ascending order.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/frequencytypes
#### Return: 
[{"id":1,"name":"at least","description":"at least","rank":1,"default":true},{"id":2,"name":"first","description":"first","rank":2,"default":false}]

### GET /api/protected/frequencytypes/{id}
Returns the frequency type with the specified numerical unique id, or a 404 (NOT FOUND) status code if no frequency type with the specified id is supported.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/frequencytypes/1
#### Return: 
{"id":1,"name":"at least","description":"at least","rank":1,"default":true}

### GET /api/protected/frequencytypes/byname/{name}
Returns the frequency type with the specified unique name, or a 404 (NOT FOUND) status code if no frequency type exists with the specified name.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/frequencytypes/byname/at%20least
#### Return: 
{"id":1,"name":"at least","description":"at least","rank":1,"default":true}

## Temporal relation operators

### GET /api/protected/relationops
Gets a list of the possible temporal relation operators in rank order.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/relationops
#### Return: 
[{"id":1,"name":"before","description":"before","rank":1,"type":"SEQUENTIAL","default":true},{"id":2,"name":"after","description":"after","rank":2,"type":"SEQUENTIAL","default":false},{"id":3,"name":"around","description":"around","rank":3,"type":"OVERLAPPING","default":false}]

### GET /api/protected/relationops/{id}
Returns the temporal relation operator with the specified numerical unique id, or a 404 (NOT FOUND) status code if no temporal relation operator exists with the specified id.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/relationops/1
#### Return: 
{"id":1,"name":"before","description":"before","rank":1,"type":"SEQUENTIAL","default":true}

### GET /api/protected/relationops/byname/{name}
Returns the temporal relation operator with the specified unique name, or a 404 (NOT FOUND) status code if no temporal relation operator with the specified name is supported.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/relationops/byname/before
#### Return: 
{"id":1,"name":"before","description":"before","rank":1,"type":"SEQUENTIAL","default":true}

## Value threshold operators

### GET /api/protected/thresholdsops
Gets a list of the supported value threshold operators.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/thresholdsops
#### Return: 
[{"id":1,"name":"any","description":"any"},{"id":2,"name":"all","description":"all"}]

### GET /api/protected/thresholdsops/{id}
Returns the value threshold operator with the specified numerical unique id, or a 404 (NOT FOUND) status code if no value threshold operator exists with the specified id.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/thresholdsops/1
#### Return: 
{"id":1,"name":"any","description":"any"}

### GET /api/protected/thresholdsops/byname/{name}
Returns the value threshold operator with the specified unique name, or a 404 (NOT FOUND) status code if no value threshold operator with the specified name is supported.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/thresholdsops/byname/any
#### Return: 
{"id":1,"name":"any","description":"any"}

## Value comparators

### GET /api/protected/valuecomps
Gets a list of the supported value comparators in rank order.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/valuecomps
#### Return: 
[{"id":5,"name":"<","description":"less than","threshold":"UPPER_ONLY","rank":1},{"id":6,"name":"<=","description":"less than or equal to","threshold":"UPPER_ONLY","rank":2},{"id":1,"name":"=","description":"equals","threshold":"BOTH","rank":3},{"id":2,"name":"not=","description":"not equals","threshold":"BOTH","rank":4},{"id":3,"name":">","description":"greater than","threshold":"LOWER_ONLY","rank":5},{"id":4,"name":">=","description":"greater than or equal to","threshold":"LOWER_ONLY","rank":6}]

### GET /api/protected/valuecomps/{id}
Returns the value comparator operator with the specified numerical unique id, or a 404 (NOT FOUND) status code if no value comparator operator exists with the specified id.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/valuecomps/1
#### Return: 
{"id":1,"name":"=","description":"equals","threshold":"BOTH","rank":3}

### GET /api/protected/valuecomps/byname/{name}
Returns the value comparator operator with the specified unique name, or a 404 (NOT FOUND) status code if no value comparator operator with the specified name is supported.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/valuecomps/byname/=
#### Return: 
{"id":1,"name":"=","description":"equals","threshold":"BOTH","rank":3}

## Time units

### GET /api/protected/timeunits
Gets a list of the supported time units in rank order.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/timeunits
#### Return: 
[{"id":3,"name":"minute","description":"minutes","rank":1,"default":false},{"id":2,"name":"hour","description":"hours","rank":2,"default":false},{"id":1,"name":"day","description":"days","rank":3,"default":true}]

### GET /api/protected/timeunits/{id}
Returns the time unit with the specified numerical unique id, or a 404 (NOT FOUND) status code if no time unit exists with the specified id.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/timeunits/1
#### Return: 
{"id":1,"name":"day","description":"days","rank":3,"default":true}

### GET /api/protected/timeunits/byname/{name}
Returns the time unit with the specified unique name, or a 404 (NOT FOUND) status code if no time unit with the specified name is supported.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/timeunits/byname/day
#### Return: 
{"id":1,"name":"day","description":"days","rank":3,"default":true}

## Source configs

### GET /api/protected/sourceconfig
Gets a list of the available source configurations.
#### Example:
#### URL: 
https://localhost:8443/eureka-services/api/protected/timeunits/byname/day
#### Return: 
{"id":1,"name":"day","description":"days","rank":3,"default":true}

### GET /api/protected/sourceconfig/{id}
Returns the source configuration with the specified numerical unique id, or the 404 (NOT FOUND) status code if no source configuration with that id exists that is accessible by the current user.

### GET /api/protected/sourceconfig/parameters/list
Gets a list of the available source configurations' parameter names and values.

### GET /api/protected/sourceconfig/parameters/{id}
Returns the parameter names and values for the source configuration with the specified numerical unique id, or the 404 (NOT FOUND) status code if no source configuration with that id exists that is accessible by the current user.

## User-defined concepts

### GET /api/protected/phenotypes[?summarize=yes|no]
Returns the concepts accessible by the current user. Optionally, return each concept in a summarized form suitable for listing.

### GET /api/protected/phenotypes/{key}[?summarize=yes|no]
Returns the concept with the specified key, or the 404 (NOT FOUND) status code if no such concept exists. Optionally, return each concept in a summarized form suitable for listing.

### POST /api/protected/phenotypes
Creates a new concept.

### PUT /api/protected/phenotypes
Saves an existing concept.

### DELETE /api/protected/phenotypes/{userId}/{key}
Deletes the specified concept.

## System concepts

### GET /api/protected/concepts
Returns the top-level system concepts accessible by the current user. Optionally, return each concept in a summarized form suitable for listing.

### POST /api/protected/concepts
Form parameters:
* key: The keys of the system concepts of interest (optional). If omitted, the empty list is returned.
* summarize: yes or no if you want returned concepts in a summarized form suitable for listing (optional).
Returns the requested system concepts that are accessible by the current user. Optionally, returns each concept in a summarized form suitable for listing.

### GET /api/protected/concepts/{key}
Gets the requested system concept with the specified key or the 404 (NOT FOUND) status code if no such system concept exists and is accessible to the current user. 

### GET /api/protected/concepts/propsearch/{searchKey}
Gets the system concepts with the specified text in their display name, case insensitive.

### GET /api/protected/concepts/search/{searchKey}
Gets a list of the keys of the system concepts with the specified text in their display name, case insensitive.

## Password reset

###POST /api/passwordresetrequest/{username}
Resets the password for the user with the specified unique username.