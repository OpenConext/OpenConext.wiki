[COmanage](http://www.internet2.edu/products-services/trust-identity-middleware/comanage/) is a collaboration platform developed out of [Internet2](http://www.internet2.edu) that allows an organisation to create complex enrollment workflows, identity management audit reports, and more.  Where OpenConext has focused on an excellent user experience, COmanage has in turn focused on identity management for virtual organizations.  While OpenConext does not require COmanage as a backend registry, using COmanage will allow for more fine-grained control on enrollment, user, and group management.

Below are the instructions for configuring OpenConext to use a COmanage installation. 

## OpenConext

Install OpenConext as per the instructions found on the [[Installation Instructions|Installation Instructions]] page.  The rest of these instructions assume you are working from an OpenConext test VM installation.

## Install the COmanage Registry

**Note that connecting COmanage requires COmanage Registry version 0.9 or later.**

Install COmanage as per the instructions found on the [COmanage installation](https://spaces.internet2.edu/display/COmanage/Registry+Installation_) pages.

## Create a REST user

Platform >> API Users (rest / testrest)

## Configure OpenConext to use COmanage Registry Groups

### Follow the Configuring External Group Providers instructions

1. Access the “Manage” link
1. Login using OpenConext Mujina IdP admin / secret
1. “Group Providers” > “Add a new Group Provider”
 1.Identifier: comanage
 1. Name: COmanage Registry
 1. Logo url: http://www.internet2.edu/media/medialibrary/2013/07/26/COmanage_204px.png 
 1. Type: OpenSocial
1. Save, then edit the new entry to specify credentials
 1. URL: https://comanage.demo.openconext.org/registry/voot
 1. Authentication: Basic Http
 1. Username/Password: REST user created above (rest / testrest)
1. A basic test to verify Registry is returning VOOT requests would be to query a URL like https://comanage.demo.openconext.org/registry/voot/groups/test@mydomain.org

### Record details required within COmanage

1. In order for OpenConext to see people in COmanage Registry, each person’s Organizational Identity must have a OpenConext-style URN in its record
 1. Collaborations >> VO >> People >> Organizational Identities
 1. Edit the selected identity
 1. Click the Identifiers tab
 1. (+) Add
    1. Type: ePTID
    1. Identifier: urn:collab:person:example.com:admin 
    1. Login: Unchecked
    1. Status: Active
1. In order for OpenConext to see email addresses for people in COmanage Registry, each person’s CO Person record must have an email address
 1. Collaborations >> VO >> People >> My Population
 1. Edit the selected CO Person
 1. Click the Email tab
 1. (+) Add
    1. Email: admin@example.com 
    1. Type: Official

## Verify External Groups

1. Login to teams, click COmanage Registry, see your groups
 1. https://teams.demo.openconext.org/teams 
 1. You can test with a command like curl -u rest:testrest -v -k https://comanage.demo.openconext.org/registry/voot/groups/urn:collab:person:example.com:admin

## Configuration Details for the COmanage instance:

Apache comanage.config

```
<VirtualHost *:443>
    ServerAdmin root@localhost
    DocumentRoot /opt/www
    ServerName comanage.demo.openconext.org
    ErrorLog                logs/comanage_error_log
    TransferLog             logs/comanage_access_log
    SSLEngine on
    SSLProtocol -ALL +SSLv3 +TLSv1
    SSLCipherSuite ALL:!aNULL:!ADH:!eNULL:!LOW:!EXP:!RC4-MD5:RC4+RSA:+HIGH:+MEDIUM
    SSLCertificateFile    /etc/httpd/keys/openconext.pem
    SSLCertificateKeyFile /etc/httpd/keys/openconext.key
    SSLCACertificateFile  /etc/httpd/keys/openconext_ca.pem
</VirtualHost>
```

```
<Directory "/opt/www/comanage-registry">
    Options Indexes FollowSymLinks
    DirectoryIndex index.php
    AllowOverride All
    Order allow,deny
    Allow from all
</Directory>
```
