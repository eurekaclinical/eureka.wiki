<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta http-equiv="Content-Style-Type" content="text/css" />
  <meta name="generator" content="pandoc" />
  <title></title>
  <style type="text/css">
    code{white-space: pre;} 
    #wiki-body{width: 100%;}
    #wiki-rightbar {
    position: absolute;
    right: -180px;
    top: 118px;
    background-color: #fff;
}

#wiki-rightbar:hover {
    transform: translateX(-180px);
    -webkit-transition: all 0.4s;
    -moz-transition: all 0.4s;
    transition: all 0.4s;
    z-index: 20000;
}

  </style>
</head>
<body>
<table>
<thead>
<tr class="header">
<th align="left">Input</th>
<th align="left">operation</th>
<th align="left">Method</th>
<th align="left">URL</th>
<th align="left">input Parameters</th>
<th align="left">Output Parameters</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">AuthenticationMethodResource</td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/authenticationmethod</td>
<td align="left"> </td>
<td align="left"> </td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/authenticationmethod/{id}</td>
<td align="left">Path parameter - ID</td>
<td align="left"> </td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/authenticationmethod/byname/{name}</td>
<td align="left">Path parameter - name</td>
<td align="left"> </td>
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
<td align="left">UserResource</td>
<td align="left">getUsers</td>
<td align="left">GET</td>
<td align="left">/api/protected/users</td>
<td align="left"> </td>
<td align="left">List&lt;User&gt;</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getUserById</td>
<td align="left">GET</td>
<td align="left">/api/protected/users/byid/{id}</td>
<td align="left">Path parameter - ID</td>
<td align="left">User</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getMe</td>
<td align="left">GET</td>
<td align="left">/api/protected/users/me</td>
<td align="left"> </td>
<td align="left">User</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">addUser</td>
<td align="left">POST</td>
<td align="left">/api/protected/users</td>
<td align="left">User object</td>
<td align="left"> </td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">changePassword</td>
<td align="left">POST</td>
<td align="left">/api/protected/users/passwordchangerequest</td>
<td align="left">PasswordChangeRequest Object</td>
<td align="left">void</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">putUser</td>
<td align="left">PUT</td>
<td align="left">/api/protected/users/</td>
<td align="left">User object</td>
<td align="left">Response</td>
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
<td align="left">UserRequestResource</td>
<td align="left">addUser</td>
<td align="left">POST</td>
<td align="left">/api/userrequest/new</td>
<td align="left">UserRequest object</td>
<td align="left">void</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">verifyUser</td>
<td align="left">PUT</td>
<td align="left">/api/userrequest/verify/</td>
<td align="left">Path Parameter- verification code</td>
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
<td align="left">RoleResource</td>
<td align="left">getRole</td>
<td align="left">GET</td>
<td align="left">/api/protected/role/{id}</td>
<td align="left">Path parameter - ID</td>
<td align="left">Role</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getRoles()</td>
<td align="left">GET</td>
<td align="left">/api/protected/role/list</td>
<td align="left"> </td>
<td align="left">List&lt;Role&gt;</td>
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
<td align="left">JobResource</td>
<td align="left">submitJob</td>
<td align="left">POST</td>
<td align="left">/api/protected/jobs</td>
<td align="left">JobSpec Object</td>
<td align="left">Response</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getJob</td>
<td align="left">GET</td>
<td align="left">/api/protected/jobs/{id}</td>
<td align="left">Path parameter - ID</td>
<td align="left">Job</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">getJobsDesc</td>
<td align="left">GET</td>
<td align="left">/api/protected/jobs</td>
<td align="left">query param - order(optional)</td>
<td align="left">List&lt;Job&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getJobStats</td>
<td align="left">GET</td>
<td align="left">/api/protected/jobs/{jobId}/stats/{key}</td>
<td align="left">Path parameter - JobId/Key(key can be optional)</td>
<td align="left">Statistics</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left"> </td>
<td align="left">GET</td>
<td align="left">/api/protected/jobs/status</td>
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
<td align="left">FileResource</td>
<td align="left">upload</td>
<td align="left">POST</td>
<td align="left"><strong>/protected/file/upload/{sourceConfigId}/{sourceId}</strong></td>
<td align="left">SourceConfigId and sourceId are the parameters</td>
<td align="left">Response</td>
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
<td align="left">DestinationResource</td>
<td align="left">getDestinations</td>
<td align="left">GET</td>
<td align="left">/api/protected/destinations</td>
<td align="left">Without query paramter it gets all destinations. If we want to filter by type pass in the queryParameter - type(I2B2,COHORT,PATIENT_SET_SENDER)</td>
<td align="left">List&lt;Destination&gt;</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">createDestination</td>
<td align="left">POST</td>
<td align="left">/api/protected/destinations</td>
<td align="left">ETLDestination Object. Based on the type=COHORT/I2B2 the json is mapped to appropriate subtype of ETLDestination</td>
<td align="left">void</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">updateDestination</td>
<td align="left">PUT</td>
<td align="left">/api/protected/destinations</td>
<td align="left">ETLDestination Object. Based on the type=COHORT/I2B2 the json is mapped to appropriate subtype of ETLDestination</td>
<td align="left">void</td>
</tr>
<tr class="odd">
<td align="left"> </td>
<td align="left">getDestination</td>
<td align="left">GET</td>
<td align="left">/api/protected/destinations/{id}</td>
<td align="left">Path parameter -ID</td>
<td align="left">Destination</td>
</tr>
<tr class="even">
<td align="left"> </td>
<td align="left">deleteDestination</td>
<td align="left">DELETE</td>
<td align="left">/api/protected/destinations/{id}</td>
<td align="left">Path parameter -ID</td>
<td align="left">void</td>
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
</tbody>
</table>
</body>
</html>
