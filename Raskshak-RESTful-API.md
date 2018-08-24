Rakshak provides RESTful API for retrieving and managing group
membership in addition to APIs for authenticating the users. These APIs
can be summarized as follows :

-   <span class="TOCOutline">1</span> [Ping](#Rakshak-RESTfulAPI-Ping)
-   <span class="TOCOutline">2</span>
    [IssueToken](#Rakshak-RESTfulAPI-IssueToken)
-   <span class="TOCOutline">3</span>
    [ValidateToken](#Rakshak-RESTfulAPI-ValidateToken)
-   <span class="TOCOutline">4</span>
    [GetUsers](#Rakshak-RESTfulAPI-GetUsers)
-   <span class="TOCOutline">5</span>
    [GetGroups](#Rakshak-RESTfulAPI-GetGroups)
-   <span class="TOCOutline">6</span>
    [ManageGroups](#Rakshak-RESTfulAPI-ManageGroups)
    -   <span class="TOCOutline">6.1</span>
        [CreateOrModifyGroup](#Rakshak-RESTfulAPI-CreateOrModifyGroup)
    -   <span class="TOCOutline">6.2</span>
        [AssignUserToGroups](#Rakshak-RESTfulAPI-AssignUserToGroups)
    -   <span class="TOCOutline">6.3</span>
        [RemoveUsersFromGroup](#Rakshak-RESTfulAPI-RemoveUsersFromGroup)
    -   <span class="TOCOutline">6.4</span>
        [RemoveGroup](#Rakshak-RESTfulAPI-RemoveGroup)
-   <span class="TOCOutline">7</span> [Features implemented in various
    Identity Providers for Rakshak](#Rakshak-RESTfulAPI-FeaturesimplementedinvariousIdentityProvidersforRakshak)

Ping<a name="Rakshak-RESTfulAPI-Ping"></a>
----

See if the Rakshak is running

``` theme:
HTTP GET http://localhost:1111/securityTokenService/ping
```

If Rakshak is up and running it should return the following message 

``` theme:
I am alive
```

IssueToken<a name="Rakshak-RESTfulAPI-IssueToken"></a>
----------

Authenticate user and issue a SAML token

``` theme:
HTTP GET http://localhost:1111/securityTokenService/<<identity-service-name>>/issueToken
```

The username/password of the user must be provided in the
<a href="http://en.wikipedia.org/wiki/Basic_access_authentication" class="external-link">HTTP Authorization Header</a>

If successful, the server responds with a SAML token.

ValidateToken<a name="Rakshak-RESTfulAPI-ValidateToken"></a>
-------------

Validate a SAML token

``` theme:
HTTP POST http://localhost:1111/securityTokenService/<<identity-service-name>>/validateToken
```

The body of the POST request must contain the SAML token to be validated

GetUsers<a name="Rakshak-RESTfulAPI-GetUsers"></a>
--------

Get a list of all users from the underlying IDP

``` theme:
HTTP GET http://localhost:1111/securityTokenService/<<identity-service-name>>/extensions/getUsers
```

returns a list of Users encoded in JSON format :

``` theme:
[
  {
    "name": "plzsp",
    "email": "plzsp@example.org",
    "firstName": "plzsp",
    "lastName": "plzsp"
  },
  {
    "name": "jtshw",
    "email": "jtshw@example.org",
    "firstName": "jtshw",
    "lastName": "jtshw"
  }
]
```

GetGroups<a name="Rakshak-RESTfulAPI-GetGroups"></a>
---------

Get a list of all groups from the IDP

``` theme:
HTTP GET http://localhost:1111/securityTokenService/<<identity-service-name>>/extensions/getGroups
```

returns a list of Groups encoded in JSON format :

``` theme:
[
  {
    "name": "Student",
    "users": [
      "ameen"
    ],
    "description": "Group of Student"
  },
  {
    "name": "Test-Group-1",
    "users": [
      "ameen",
      "ashish",
      "nadirsaghar"
    ],
    "description": "test group 1"
  },
  {
    "name": "Top Secret",
    "users": [
      "admin"
    ],
    "description": "This is  a group of highly skilled ppl "
  }
]
```

ManageGroups<a name="Rakshak-RESTfulAPI-ManageGroups"></a>
------------

Create new group, Edit group membership of users, Delete existing groups

#### CreateOrModifyGroup<a name="Rakshak-RESTfulAPI-CreateOrModifyGroup"></a>

POST request body :

``` theme:
{ 
    "groupName" : "<<groupName>>" , 
    "groupDescription": "<<groupDescription>>" ,
    "users" : [ "userA" , "userB" , "userC" ],
    "createGroupIfNotExist" : true
}
```

 

Request :

``` theme:
HTTP POST http://localhost:1111/securityTokenService/<<identity-service-name>>/extensions/createOrModifyGroup
```

 

#### AssignUserToGroups<a name="Rakshak-RESTfulAPI-AssignUserToGroups"></a>

POST request body :

``` theme:
{ 
    "username" : "<<username>>" , 
    "groups" : [ "groupA" , "groupB" , "groupC" ]
}
```

 

Request :

``` theme:
HTTP POST http://localhost:1111/securityTokenService/<<identity-service-name>>/extensions/createOrModifyGroup
```

 

#### RemoveUsersFromGroup<a name="Rakshak-RESTfulAPI-RemoveUsersFromGroup"></a>

POST request body :

``` theme:
{ 
    "group" : "<<username>>" , 
    "users" : [ "userA" , "userB" , "userC" ]
}
```

Request :

``` theme:
HTTP POST http://localhost:1111/securityTokenService/<<identity-service-name>>/extensions/createOrModifyGroup
```

 

#### RemoveGroup<a name="Rakshak-RESTfulAPI-RemoveGroup"></a>

POST request body :

``` theme:
{
    "group" : "<<group>>"
}
```

 

Request :

``` theme:
HTTP POST http://localhost:1111/securityTokenService/<<identity-service-name>>/extensions/createOrModifyGroup
```

Features implemented in various Identity Providers for Rakshak<a name="Rakshak-RESTfulAPI-FeaturesimplementedinvariousIdentityProvidersforRakshak"></a>
--------------------------------------------------------------

The following table highlight support for various features provided by
different Identity Providers. Some limitation exists due to the
underlying Identity Provider technology.

|                    | IssueToken | ValidateToken | GetUsers | GetGroups | ManageGroups |
|--------------------|------------|---------------|----------|-----------|--------------|
| LDAP               | X          | X             | X        | X         | X            |
| LDAP/CSM           | X          | X             | X        | X         | O            |
| Dorian/GridGrouper | X          | X             | O        | O         | O            |
| Property File      | X          | X             | X        | X         | O            |