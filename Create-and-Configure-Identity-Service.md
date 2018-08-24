Identity Service
----------------

Using the admin console provided by Rakshak, a system administrator can
create/edit Identity Services. Identity Service is an abstraction for
common security-related services such as user authentication and group
membership management. Rakshak provides out of box support for the
following types of Identity Providers:

-   LDAP - Authentication and Group Membership using LDAP 
-   LDAP/CSM - Authentication using LDAP and Group Membership using CSM
-   Property File Based - Authentication and Group Membership using a
    property file. Used in test environments.
-   Dorian/Grid Grouper - Authentication using Dorian and Group
    Membership using GridGrouper.

Creating an LDAP based Identity Service
--------------------------------------

After signing into the admin console, click on the <span
style="color: rgb(0,0,255);">`Create New Service`</span> Button.

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="https://user-images.githubusercontent.com/225631/44598516-42f92e80-a7a1-11e8-9135-8c1baa18416c.png" width="1000" /></span>

 

From the Identity Provider choose LDAP Identity Provider and copy/paste
following configuration in the text-box :

``` theme:
{
    "ldapConfiguration" : {
        "ldapHost" : "localhost" ,
        "ldapPort" : 10389 ,
        "baseDN" : "dc=sharmalab,dc=bmi,dc=emory,dc=edu",
        "dnTemplate" : "cn=%s,ou=people,dc=sharmalab,dc=bmi,dc=emory,dc=edu",
        "bindUsername" : "nadirsaghar",
        "bindPassword" : "temp",
        "searchUsersLdapQuery" : "ou=people" ,
        "searchGroupsLdapQuery" : "ou=groups"   
    } ,
    "issuerName" : "Emory University" ,
    "tokenLifetime" : 3600
}
```

 

ldapHost: LDAP Server hostname

ldapPort: LDAP Server port

baseDN: DN of the base search path

dnTemplate: DN template for constructing DN of users for authentication

bindUsername: Username for bind operation. Must have proper permissions
to read/write LDAP database

bindPassword: Password

searchUsersLdapQuery: Query to search for Users

searchGroupsLdapQuery: Query to search for Groups

issuerName: Name of the Issuer. This name is embedded in the SAML token
returned by the issueToken request

tokenLifetime: Lifetime of SAML token in seconds

 

Click on the save button to create the service. The base URL of this new
service will be <span
style="color: rgb(0,0,255);">`http://localhost:1111/securityTokenService/<<service-name>>.`<span
style="color: rgb(0,0,0);"> Use this value to configure the
security-dashboard in AIME/Bindaas.</span></span>

<span style="color: rgb(0,0,255);"><span style="color: rgb(0,0,0);">  
</span></span>

Creating a Dorian/GridGrouper based Identity Service
----------------------------------------------------

After signing into the admin console, click on the <span
style="color: rgb(0,0,255);">`Create New Service`</span> Button.

From the Identity Provider choose LDAP Identity Provider and copy/paste
following configuration in the text-box :

``` theme:
{"baseSTSUrl":"https://secure01.cci.emory.edu:8443/SecurityTokenServicePF/rest/STS","host":"secure01.cci.emory.edu","protocol":"https","port":8443}
```

 

baseSTSUrl: Base URL of STS 1.0

host: hostname of the service

port: service port

Click on the save button to create the service. The base URL of this new
service will be <span
style="color: rgb(0,0,255);">`http://localhost:1111/securityTokenService/<<service-name>>.`<span
style="color: rgb(0,0,0);"> Use this value to configure the
security-dashboard in AIME/Bindaas.</span></span>

<span style="color: rgb(0,0,255);"><span style="color: rgb(0,0,0);">  
</span></span>



Creating an LDAP/CSM based Identity Service
------------------------------------------

After signing into the admin console, click on the <span
style="color: rgb(0,0,255);">`Create New Service`</span> Button.

From the Identity Provider choose LDAP Identity Provider and copy/paste
following configuration in the text-box :

``` theme:
{"ldapConfiguration":{"ldapUrl":"ldap://10.28.163.89:1389","dnTemplate":"cn=%s,ou=Users,dc=cancerimagingarchive,dc=net","searchUsersLdapQuery":"ou=Users,dc=cancerimagingarchive,dc=net"},"csmConfiguration":{"username":"nciaadmin","password":"passwd","jdbcUrl":"jdbc:mysql://10.28.163.67:3306/ncia","jdbcDriver":"com.mysql.jdbc.Driver"},"issuerName":"TCIA"}
```

 

ldapUrl: Base LDAP URL

dnTemplate: Template for construcing DN from usernames

searchUsersLdapQuery: LDAP query for searching Users

Click on the save button to create the service. The base URL of this new
service will be <span
style="color: rgb(0,0,255);">`http://localhost:1111/securityTokenService/<<service-name>>.`<span
style="color: rgb(0,0,0);"> Use this value to configure the
security-dashboard in AIME/Bindaas.</span></span>

<span style="color: rgb(0,0,255);"><span style="color: rgb(0,0,0);">  
</span></span>

Creating a File-based Identity Service
--------------------------------------

After signing into the admin console, click on the <span
style="color: rgb(0,0,255);">`Create New Service`</span> Button.

From the Identity Provider choose FileBased Identity Provider and
copy/paste following configuration in the text-box :

``` theme:
{"userStore":{"admin":"password"},"groupStore":{"admin":["admin"]},"tokenLifetime":3600}
```

 

userStore: Map of usernames/passwords

groupStore: Map of groups to List of usernames

Click on the save button to create the service. The base URL of this new
service will be <span
style="color: rgb(0,0,255);">`http://localhost:1111/securityTokenService/<<service-name>>.`<span
style="color: rgb(0,0,0);"> Use this value to configure the
security-dashboard in AIME/Bindaas.</span></span>

<span style="color: rgb(0,0,255);"><span style="color: rgb(0,0,0);">  
</span></span>
