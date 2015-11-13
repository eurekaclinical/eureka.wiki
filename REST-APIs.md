## Supported authentication methods
### GET /api/protected/authenticationmethod
Returns list of authentication methods

### GET /api/protected/authenticationmethod/{id}
Returns authentication method with the specified numerical id, or a 404 (NOT FOUND) status code if no authentication method exists with the specified id.

### GET /api/protected/authenticationmethod/byname/{name}
Returns authentication method with the specified unique name, or a 404 (NOT FOUND) status code if no authentication method exists with the specified name.

## Users
### GET /api/protected/users
Returns list of all users.
Must be an admin user.

### GET /api/protected/users/{id}
Returns user with the specified numerical id, or a 404 (NOT FOUND) status code if no user exists with the specified id.
If an admin user, can call with any valid user id.
If a regular user, can only call with the current user's id, or returns the 403 (FORBIDDEN) status code.

### GET /api/protected/users/me
Returns the currently logged in user.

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

### GET /api/protected/role/{id}
Gets the role with the specified numerical id, or a 404 (NOT FOUND) status code if no role exists with the specified id.
Returns the corresponding role.
Must be an admin user.

### GET /api/protected/role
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


<tr class="even">
<td align="left">FrequencyTypeResource</td>
<td align="left"> </td>
<td align="left">Get</td>
<td align="left">/api/protected/frequencytype/list</td>
<td align="left"> </td>
<td align="left">List&lt;FrequencyType&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getFrequencyTypesAsc</td>
<td align="left">GET</td>
<td align="left">/api/protected/frequencytype/listasc</td>
<td align="left"> </td>
<td align="left">List&lt;FrequencyType&gt;</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/frequencytype/id</td>
<td align="left"> </td>
<td align="left">FrequencyType</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/frequencytype/byname/{name}</td>
<td align="left"> </td>
<td align="left">FrequencyType</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getDefaultFrequencyType</td>
<td align="left">GET</td>
<td align="left">/api/protected/frequencytype/default</td>
<td align="left"> </td>
<td align="left">FrequencyType</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left">LoginTypeResource</td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left">OAuthProviderResource</td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/oauthprovider/list</td>
<td align="left"> </td>
<td align="left">List&lt;OAuthProvider&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getOAuthProvider</td>
<td align="left">GET</td>
<td align="left">/api/protected/oauthprovider/{id}</td>
<td align="left"> </td>
<td align="left">OAuthProvider</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getOAuthProviderByName</td>
<td align="left">GET</td>
<td align="left">/api/protected/oauthprovider/byname/{name}</td>
<td align="left"> </td>
<td align="left">OAuthProvider</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left">RelationOperatorResource</td>
<td align="left">getRelationOperators</td>
<td align="left">GET</td>
<td align="left">/api/protected/relationop/list</td>
<td align="left"> </td>
<td align="left">List&lt;RelationOperator&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getRelationOperatorsAsc</td>
<td align="left">GET</td>
<td align="left">/api/protected/relationop/listasc</td>
<td align="left"> </td>
<td align="left">List&lt;RelationOperator&gt;</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getRelationOperatorByName</td>
<td align="left">GET</td>
<td align="left">/api/protected/relationop/byname/{name}</td>
<td align="left"> </td>
<td align="left">RelationOperator</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getDefaultRelationOperator</td>
<td align="left">GET</td>
<td align="left">/api/protected/relationop/default</td>
<td align="left"> </td>
<td align="left">RelationOperator</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getRelationOperator</td>
<td align="left">GET</td>
<td align="left">/api/protected/relationop/{id}</td>
<td align="left"> </td>
<td align="left">RelationOperator</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left">ThresholdsOperatorResource</td>
<td align="left">getThresholdsOperators</td>
<td align="left">GET</td>
<td align="left">/api/protected/thresholdsop/list</td>
<td align="left"> </td>
<td align="left">List&lt;ThresholdsOperator&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getThresholdsOperator</td>
<td align="left">GET</td>
<td align="left">/api/protected/thresholdsop/{id}</td>
<td align="left"> </td>
<td align="left">ThresholdsOperator</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getThresholdsOperatorByName</td>
<td align="left">GET</td>
<td align="left">/api/protected/thresholdsop/byname/{name}</td>
<td align="left"> </td>
<td align="left">ThresholdsOperator</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left">ValueComparatorResource</td>
<td align="left">getValueComparators</td>
<td align="left">GET</td>
<td align="left">/api/protected/valuecomps/list</td>
<td align="left"> </td>
<td align="left">List&lt;ValueComparator&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getValueComparatorsAsc</td>
<td align="left">GET</td>
<td align="left">/api/protected/valuecomps/listasc</td>
<td align="left"> </td>
<td align="left">List&lt;ValueComparator&gt;</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getValueComparator</td>
<td align="left">GET</td>
<td align="left">/api/protected/valuecomps/{id}</td>
<td align="left"> </td>
<td align="left">ValueComparator</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getValueComparatorByName</td>
<td align="left">GET</td>
<td align="left">/api/protected/valuecomps/byname/{name}</td>
<td align="left"> </td>
<td align="left">ValueComparator</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="odd">
<td align="left">TimeUnitResource</td>
<td align="left">getTimeUnits</td>
<td align="left">GET</td>
<td align="left">/api/protected/timeunit/list</td>
<td align="left"> </td>
<td align="left">List&lt;TimeUnit&gt;</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getTimeUnitsAsc</td>
<td align="left">GET</td>
<td align="left">/api/protected/timeunit/listasc</td>
<td align="left"> </td>
<td align="left">List&lt;TimeUnit&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getTimeUnit</td>
<td align="left">GET</td>
<td align="left">/api/protected/timeunit/{id}</td>
<td align="left"> </td>
<td align="left">TimeUnit</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getTimeUnitByName</td>
<td align="left">GET</td>
<td align="left">/api/protected/timeunit/byname/{name}</td>
<td align="left"> </td>
<td align="left">TimeUnit</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left">SourceConfigResource</td>
<td align="left">getSourceConfigs</td>
<td align="left">GET</td>
<td align="left">/api/protected/sourceconfig</td>
<td align="left"> </td>
<td align="left">List&lt;SourceConfig&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getSourceConfig</td>
<td align="left">GET</td>
<td align="left">/api/protected/sourceconfig/{id}</td>
<td align="left"> </td>
<td align="left">SourceConfig</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getSourceConfigParams</td>
<td align="left">GET</td>
<td align="left">/api/protected/sourceconfig/parameters/list</td>
<td align="left"> </td>
<td align="left">List&lt;SourceConfigParams&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/sourceconfig/parameters/{id}</td>
<td align="left"> </td>
<td align="left">SourceConfigParams</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="odd">
<td align="left">DataelementResource</td>
<td align="left">getUserElements</td>
<td align="left">GET</td>
<td align="left">/api/protected/dataelement/</td>
<td align="left">Query parameter to summarize</td>
<td align="left">List&lt;DataElement&gt;</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getUserElement</td>
<td align="left">GET</td>
<td align="left">/api/protected/dataelement/{key}</td>
<td align="left">Path Parameter -Key, Query parameter-summarize</td>
<td align="left">DataElement</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">SaveUserElement</td>
<td align="left">POST</td>
<td align="left">/api/protected/dataelement/</td>
<td align="left">DataElement Object</td>
<td align="left">void</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">UpdateUserElement</td>
<td align="left">PUT</td>
<td align="left">/api/protected/dataelement</td>
<td align="left">DataElement Object</td>
<td align="left">void</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">DeleteUserElement</td>
<td align="left">DELETE</td>
<td align="left">/api/protected/dataelement/{userId}/{key}</td>
<td align="left">Check if {key} can be the only path parameter</td>
<td align="left">void</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="odd">
<td align="left">SystemDataElementResource</td>
<td align="left">getSystemElements</td>
<td align="left">GET</td>
<td align="left">/api/protected/systemelement</td>
<td align="left"> </td>
<td align="left">List&lt;SystemElement&gt;</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getSystemElement</td>
<td align="left">POST</td>
<td align="left">/api/protected/systemelement</td>
<td align="left">-@FormParam(&quot;key&quot;) List&lt;String&gt; inKeys, Formparam-summarize</td>
<td align="left">List&lt;SystemElement&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getSystemElement</td>
<td align="left">GET</td>
<td align="left">/api/protected/systemelement/{key}</td>
<td align="left"> </td>
<td align="left">SystemElement</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getSystemElementSearchResults</td>
<td align="left">GET</td>
<td align="left">/api/protected/systemelement/propsearch/{searchKey}</td>
<td align="left">SearchKey Is the path Parameter</td>
<td align="left">List&lt;SystemElement&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left">PasswordResetResource</td>
<td align="left">resetPassword</td>
<td align="left">POST</td>
<td align="left">/api/passwordresetrequest/{username}</td>
<td align="left">username is the path parameter</td>
<td align="left">coid</td>
</tr>
</body>
</html>