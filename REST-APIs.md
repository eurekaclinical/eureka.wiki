The page documents the REST API calls for the Eureka! Services layer.

## Supported authentication methods 
### GET /api/protected/authenticationmethods
Returns a list of authentication methods.
#### Example:
#### URL:    
https://localhost:8443/eurekaclinical-user-service/api/protected/authenticationmethods
#### Return: 
[{"id":1,"name":"LOCAL","description":"Stored within Eureka!"},{"id":2,"name":"LDAP","description":"Managed by an LDAP server"},{"id":3,"name":"OAUTH","description":"Managed by an OAuth provider"}]

### GET /api/protected/authenticationmethods/{id}
Returns authentication method with the specified numerical id, or a 404 (NOT FOUND) status code if no authentication method exists with the specified id.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/authenticationmethods/1
#### Return: 
{"id":1,"name":"LOCAL","description":"Stored within Eureka!"}

### GET /api/protected/authenticationmethods/byname/{name}
Returns authentication method with the specified unique name, or a 404 (NOT FOUND) status code if no authentication method exists with the specified name.

## Users
### GET /api/protected/users
Returns list of all users.
Must be an admin user.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/users
#### Return: 
[{"type":"LOCAL","id":1,"username":"superuser","roles":[1,2],"created":null,"active":true,"firstName":"super","lastName":"user","fullName":"Superuser","email":"no-reply@localhost","organization":"N/A","lastLogin":1483982872983,"title":null,"department":null,"loginType":"INTERNAL","verified":true,"verificationCode":null,"password":"","passwordExpiration":}]

### GET /api/protected/users/{id}
Returns user with the specified numerical id, or a 404 (NOT FOUND) status code if no user exists with the specified id.
If an admin user, can call with any valid user id.
If a regular user, can only call with the current user's id, or returns the 403 (FORBIDDEN) status code.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/users/1
#### Return: 
[{"type":"LOCAL","id":1,"username":"superuser","roles":[1,2],"created":null,"active":true,"firstName":"super","lastName":"user","fullName":"Superuser","email":"no-reply@localhost","organization":"N/A","lastLogin":1483982872983,"title":null,"department":null,"loginType":"INTERNAL","verified":true,"verificationCode":null,"password":"","passwordExpiration":}]

### GET /api/protected/users/me
Returns the currently logged in user.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/users/me
#### Return: 
[{"type":"LOCAL","id":1,"username":"superuser","roles":[1,2],"created":null,"active":true,"firstName":"super","lastName":"user","fullName":"Superuser","email":"no-reply@localhost","organization":"N/A","lastLogin":1483982872983,"title":null,"department":null,"loginType":"INTERNAL","verified":true,"verificationCode":null,"password":"","passwordExpiration":}]

### POST /api/protected/users
Creates a new user.
If successful, returns the created user's URI and a 302 (CREATED) status code.
Must be an admin user.

### POST /api/protected/users/passwordchangerequest
Submits a password change request for the current user.
Returns nothing.

### PUT /api/protected/users/{id}
Submits an updated user with the specified unique numerical id.
If an admin user, can call with any valid user id.
If a regular user, can only call with the current user's id.
Returns nothing.

## User account requests

### POST /api/userrequest
Submits a new user request.
If successful, returns the user request's URI and a 302 (CREATED) status code.

### PUT /api/userrequest/verify/{code}
Verifies a previously submitted user account request.
Returns nothing.

## Password resets

### POST /passwordreset/{username}
Submits a password reset request for the user with the specified username.
Returns nothing.

## User role information

### GET /api/protected/roles/{id}
Gets the role with the specified numerical id, or a 404 (NOT FOUND) status code if no role exists with the specified id.
Returns the corresponding role.
Must be an admin user.

### GET /api/protected/roles
Gets a list of all roles.
Must be an admin user.

## Job information

### POST /api/protected/jobs
Submits a job. If successful, returns URL representing the job.

### GET /api/protected/jobs/{id}
Gets the job with the specified numerical unique id.

### GET /api/protected/jobs[?order=asc|desc]
Gets all jobs for the current user.
Optionally, specify whether jobs will be returned in ascending or descending order.

### GET /api/protected/jobs/status?jobId=jobId&userId=userId&state=foo&from=bar&to=baz
Gets all jobs for the current user, optionally filtered by job id, user id, state and/or date range (from date, to date).

### GET /api/protected/jobs/{jobId}/stats/{key}
Gets summary statistics for the specified job.

### GET /api/protected/jobs/latest
Gets the latest submitted job for the user.

## File uploads

### POST /protected/file/upload/{sourceConfigId}/{sourceId}
Submit a multipart form containing a file with form parameter name file for source config with the specified unique name (sourceConfigId). The sourceId is a source config-specific identifier for the file.

## Destinations

### GET /api/protected/destinations[?type=[I2B2,COHORT,PATIENT_SET_SENDER]
Gets all data destinations visible to the current user.  Optionally, filter the returned destinations by type (I2B2=i2b2 database destination, COHORT=cohort specified in the cohorts screens, PATIENT_SET_SENDER=patient set sender for the i2b2 patient set sender plugin).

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

### GET /api/protected/frequencytypes/{id}
Returns the frequency type with the specified numerical unique id, or a 404 (NOT FOUND) status code if no frequency type with the specified id is supported.

### GET /api/protected/frequencytypes/byname/{name}
Returns the frequency type with the specified unique name, or a 404 (NOT FOUND) status code if no frequency type exists with the specified name.

## OAuth providers

### GET /api/protected/oauthproviders
Returns a list of the possible OAuth providers.

### GET /api/protected/oauthproviders/{id}
Returns the OAuth provider with the specified numerical unique id, or a 404 (NOT FOUND) status code if no OAuth provider with the specified id is supported.

### GET /api/protected/oauthproviders/byname/{name}
Returns the OAuth provider with the specified unique name, or a 404 (NOT FOUND) status code if no OAuth provider exists with the specified name.

## Temporal relation operators

### GET /api/protected/relationops
Gets a list of the possible temporal relation operators in rank order.

### GET /api/protected/relationops/{id}
Returns the temporal relation operator with the specified numerical unique id, or a 404 (NOT FOUND) status code if no temporal relation operator exists with the specified id.

### GET /api/protected/relationops/byname/{name}
Returns the temporal relation operator with the specified unique name, or a 404 (NOT FOUND) status code if no temporal relation operator with the specified name is supported.

## Value threshold operators

### GET /api/protected/thresholdsops
Gets a list of the supported value threshold operators.

### GET /api/protected/thresholdsops/{id}
Returns the value threshold operator with the specified numerical unique id, or a 404 (NOT FOUND) status code if no value threshold operator exists with the specified id.

### GET /api/protected/thresholdsops/byname/{name}
Returns the value threshold operator with the specified unique name, or a 404 (NOT FOUND) status code if no value threshold operator with the specified name is supported.

## Value comparators

### GET /api/protected/valuecomps
Gets a list of the supported value comparators in rank order.

### GET /api/protected/valuecomps/{id}
Returns the value comparator operator with the specified numerical unique id, or a 404 (NOT FOUND) status code if no value comparator operator exists with the specified id.

### GET /api/protected/valuecomps/byname/{name}
Returns the value comparator operator with the specified unique name, or a 404 (NOT FOUND) status code if no value comparator operator with the specified name is supported.

## Time units

### GET /api/protected/timeunits
Gets a list of the supported time units in rank order.

### GET /api/protected/timeunits/{id}
Returns the time unit with the specified numerical unique id, or a 404 (NOT FOUND) status code if no time unit exists with the specified id.

### GET /api/protected/timeunits/byname/{name}
Returns the time unit with the specified unique name, or a 404 (NOT FOUND) status code if no time unit with the specified name is supported.

## Source configs

### GET /api/protected/sourceconfig
Gets a list of the available source configurations.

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