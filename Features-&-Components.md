## Overview

![](https://raw.githubusercontent.com/OpenConext/OpenConext/master/documentation-images/architecture_simplified.png)

All elements shown in pink boxes in the above diagram constitute the core components of OpenConext:

* Engine (engine.demo.openconext.org), a SAML2 proxy, with its management tool ServiceRegistry (SR) (serviceregistry.demo.openconext.org)
Both the IdP and SP interfaces support SAML2 only.
* API (api.demo.openconext.org), the group proxy, with it management tool Manage (manage.demo.openconext.org)
The 'incoming' interface supports both the Grouper API, as well as VOOT with either OAuth (2.0) or Basic Auth authentication
The ''outgoing' interface supports the OpenSocial/VOOT API with OAuth (2.0) based authentication.

> Note that both management tools are configured to be SAML2 SPs. Access to the management interfaces is based on 
SAML2 authentication, and group membership of a specific teams group, 'vomanage'. To take care of end-user authentication, the OAuth component of API is configured as an SP.

All other components are provided by 'third parties' like SPs (red), IdPs (yellow) and group providers (gray). To make working with OpenConext easier, several sample implementations of these can be installed as part of the OpenConext VM. These include:

* Teams (teams.demo.openconext.org), a federated self-service GUI for managing collaboration groups which uses Internet2's Grouper (installed at grouper.demo.openconext.org) as its back end,
* Mujina (mujina.demo.openconext.org), a mock SAML2 IdP and SP,
* Profile (profile.demo.openconext.org), an enduser facing SP that displays profile, groups and application information.

A MySQL database is shared between applications for storing configuration data. There is currently no support for other databases.

For more detailed information please visit one of the sections below.

##Engine

Engine is a SAML2.0 (WebSSO profile, [saml2int.org](http://saml2int.org/)) compliant authentication proxy capable of acting as an IdP or SP. The core functionality of Engine is based on Corto, a product originally developed by [WAYF](http://wayf.dk/), Denmark. For more information on Corto, please visit https://sites.google.com/site/cortopages/.

Features include:

* Integration with the ServiceRegistry
  * Engine relies on ServiceRegistry (SR) for configuring the entities.
* Entity Registration
  * Any IdP or SP configured in the SR will automatically become available for use with Engine.
  * Engine can automatically generate SAML2 metadata for both IdP and SP configuration.
  * Engine can supply either an entities descriptor or an entity description, based on the request being made to engine.
* Support for a SAML proxy
  * Proxy both SP and IdP SAML assertions
  * Consumes and delivers both urn:mace:dir as well as urn:oid style attributes from and to IdPs and SPs.
  * The attribute data of any user authenticating via Engine is cached for a configurable time period.
* Discovery Services
*  Where Are You From (WAYF) allows the user to select their home IdP from a list of IdPs that are allowed to access a specific SP. By only showing IdPs that can access that SP, the user can more easily find his/her own IdP.
* Privacy and Authorization
  * Protects user privacy by requiring user consent before releasing attributes to SPs.
  * Access Control Lists (ACLs)
    * The admin can configure which IdPs are allowed for a particular SP. Access Control Lists specify which IdPs are allowed access to specific SPs connected to the SAML Proxy.
    * The admin can configure which Group Members are allowed for a particular SP, as part of the virtual IdP (vIdP) functionality.
  * Engine can query group providers to supply group data for a user.
* Attribute Management
  * Attribute Release Policy (ARP)
    * This feature allows management of the attribute release by the platform to SPs.
  * Persistent/Transient NameID generation/storage
  * Attribute Manipulation (AM)
    * Attribute manipulation can be configured on a per SP basis to match these required by specific SPs.
* Provide a 'TEST' and a 'PROD' status for connected entities allowing for testing connections before bringing them to productions.

In a standard OpenConext VM instance, engine publishes its metadata at https://engine.demo.openconext.org

More information regarding Engine can be found at the [[wiki of Engine on GitHub|https://github.com/OpenConext/OpenConext-engineblock/wiki]].

## ServiceRegistry
ServiceRegistry (SR) is a web-based registry for SAML2 SP and IdP metadata, ARP and ACL information. It is currently also used to register OAuth metadata of entities that work with the OpenConext platform. The product is based on JANUS, developed by [WAYF](http://wayf.dk/), the Danish Federation Operator. Only a few minor configuration extensions were applied to implement JANUS into the ServiceRegistry module of OpenConext. For more information on JANUS, please visit https://github.com/janus-ssp/janus.

Features include:

* Versioning
  * SR (like JANUS) supports multiple roles as well as versioning for the data registered.
* Multiple Entity States
  * SR (like JANUS) supports multiple entity states, in OpenConext only 'TEST' and 'PROD' are supported
* Multiple ways to import SAML metadata
  * SR can use either a entity descriptor or an entities descriptor to import SAML metadata.
* Storing relevant organizational data
  * Within OpenConext JANUS is also used to store relevant organizational data (Technical and administrative contact, help desk, etc) of the IdP and/or SP. If this data cannot be obtained from the SAML metadata automatically, it needs to be entered manually.
* Handling of non-SAML metadata
  * The JANUS export module was extended so that also non-SAML metadata can be im- and exported fro one SR instance to another.
* ServiceRegistry as an SP
  * Note that with OpenConext, the ServiceRegistry acts as an SP and requires SAML authentication

_(For additional features, please see the [JANUS site](https://github.com/janus-ssp/janus).)_

In a standard OpenConext VM instance, ServiceRegistry is available at at https://serviceregistry.demo.openconext.org.

More information regarding ServiceRegistry can be found at the [[wiki of ServiceRegistry on GitHub|https://github.com/OpenConext/OpenConext-serviceregistry/wiki]].

## OpenSocial/VOOT API & API Playground

The OpenSocial/VOOT API allows for the exchange of group and person information using a standardized REST API. The OpenSocial/VOOT API implements a partial OpenSocial Container implementation, only implementing People and Group REST API calls. The API  was extended with the VOOT protocol. For authorization the REST API uses OAuth v2 (preferred) and optionally OAuth v1 (deprecated, though still functional).

The API supports three calls:

* Retrieve a list of groups the user is a member of;
* Retrieve information, i.e.: attributes of a user;
* Retrieve the list of people that are member of a group the user is also a member of.

As an example: `GET /groups/@me?sortBy=title HTTP/1.1`

Would result in:

```json
HTTP/1.1 200 OK
Content-Type: application/json
 
{
    "entry": [
        {
            "description": "Group containing employees.",
            "id": "employees",
            "title": "Employees",
            "voot_membership_role": "admin"
        },
        {
            "description": "Group containing everyone at this institute.",
            "id": "members",
            "title": "Members",
            "voot_membership_role": "member"
        }
    ],
    "itemsPerPage": 2,
    "startIndex": "0",
    "totalResults": 2
}
```

For testing purposes, the standard location for an API playground is https://api.demo.openconext.org/v1/test/. This playground makes use of OAuth configuration as configured in the OpenConext ServiceRegistry. More information on the API playground can be found in the OpenConext API pages.

In a standard OpenConext VM instance, the API is available at at https://api.demo.openconext.org, and the API playground is available at https://api.demo.openconext.org/v1/test.

More information regarding OpenSocial/VOOT API & API can be found at the [[wiki of API on GitHub|https://github.com/OpenConext/OpenConext-api/wiki]].

## Teams
Teams is a federated end-user tool for self-service management of group relationships. Teams stores its group information in Internet2's Grouper.

The teams application provides an easy to use end-user interface that allows end-users to self-manage groups after login into the application via an IdP.

Teams allows an authorized end-user to:

* create teams;
* invite and re-invite other team members, via email;
* manage team members;
* assign basic roles like admin, manager and member;
* combine groups from connected group providers into new (virtual) teams
* search for publicly available teams
* request membership of existing teams

See SURFnet's SURFteams documentation for an implementation example: https://wiki.surfnetlabs.nl/display/conextsupport/SURFteams

In a standard OpenConext VM instance, Teams is available at at https://teams.demo.openconext.org

More information regarding Teams can be found at the [[wiki of Teams on GitHub|https://github.com/OpenConext/OpenConext-teams/wiki]].

## Grouper
Grouper is the back-end service which is used by Teams hooked up to Engine to allow it to provide group relations to e.g. the OpenSocial Group API. Grouper is used as-is and only needs configuration for usage within OpenConext. In an OpenConext instance, the Grouper WebGUI is still available, though via SAML login. For more information on Grouper, please visit http://www.internet2.edu/grouper/

In a standard OpenConext VM instance, Grouper is available at at https://grouper.demo.openconext.org

## Mujina
Mujina mocks a SAML2 Identity and Service Provider (IdP & SP). Almost all characteristics of either the IdP or SP can be configured on-the-fly using a REST API. This approach removes the need for special test configuration sets in your set-up. Mujina can be used in combination with test suites like Selenium or Jmeter to automate authentication testing for your applications.

More information on Mujina can be found at its Github repositiory over at https://github.com/OpenConext/Mujina

In a standard OpenConext VM instance, Mujina is available at at https://mujina.demo.openconext.org

## Profile
Profile is an end-user application which allows an authenticated user to:

* View profile information (Attributes) that are currently registered at the OpenConext platform for the use;
* View the group providers and teams a user is a member of;
* Connect to addition group providers if these have been made available to the user;
* View and optionally revoke consent on released attributes;
* View EULA and privacy statements of connected Services

In a standard OpenConext VM instance, Profile is available at at https://profile.demo.openconext.org

## APIS
APIS is an OAuth2 authorization server that can handle multiple authorization servers and clients. Within OpenConext, this is used to protect the (new) APIs on the Cruncher and the CSA components. APIS is pushed forward as the default authorization server on an OpenConext instance.

## CSA
The CSA component provides an OAuth2-protected REST API to retrieve services that are available on an OpenConext instance.  For example, this component is used by the SURFconext Dashboard and Showroom application to display the services available on the platform and to allow users to send (connect or disconnect) requests to SURFnet.

## Cruncher
The Cruncher is a new component in OpenConext that is 'crunching' statistical information from EB into it's own database. The Cruncher keeps track of how many login actions were performed per IdP and SP combination and keeps track of the most recent login of a specific user onto an SP.  The Cruncher can be queried using (again) an OAuth2 protected REST API.

## Integration Testing
During the summer months we have made a start with an integration test suite on top of OpenConext VM using Selenium IDE (a browser plugin for Firefox).  When you start a new installation (as opposed to an upgrade) you will also see a question about installing tools for integration testing. This should be considered as a good start and not a finished product at the moment. (2013-09-16)