There are several tools available on the Internet that can be quite useful to use in an OpenConext installation.

## phpLDAPadmin
http://phpldapadmin.sourceforge.net/

This tool can be used to view the contents of the LDAP in your browser.

You can lookup entries and see all atributes values which can be useful to understand authentication and attributes.

Every login which goes through an IdP and authenticates succesful becomes an LDAP entry. Static accounts e.g. in the DIY IdP become an entry when used for the first time. Ad-Hoc accounts e.g. with the Mujina IdP also become an entry when used for the first time.

### Installation and Configuration

note: path names are examples, filenames based on latest version on moment of writing

- Download latest version via phpLDAPadmin website:

- http://sourceforge.net/projects/phpldapadmin/files/

- Extract:
`tar xzf phpldapadmin-1.2.3.tgz -C /opt/www/`

- Rename:
`mv /opt/www/phpldapadmin-1.2.3 /opt/www/phpldapadmin`
 

### Create vhost file

You can easily reuse an existing vhost file on the OpenConext VM
`cp /etc/httpd/conf.d/manage.conf /etc/httpd/conf.d/ldapadmin.conf`

- Edit the following lines at the top of the ldapadmin.conf file to:

```
  DocumentRoot "/opt/www/phpldapadmin"
   ServerName ldapadmin.demo.openconext.org
    <Directory "/opt/www/phpldapadmin/">
```
Leave the rest of the file unharmed!

### Add to hosts file

- edit the file `/etc/hosts`

- add the domain ldapadmin.demo.openconext.org at the end of the string with domains

- Restart apache
`apachectl restart`

- Create config file
copy the config.php.example file to the definitive config file
`cp /opt/www/phpldapadmin/config/config.php.example /opt/www/phpldapadmin/config/config.php`
 

- Add host to your local hosts file (if needed)

If you connect to the OpenConext VM from an external IP, do not forget to also add the hostname ldapadmin.demo.openconext.org to you local hosts file or DNS

### LOGIN

https://ldapadmin.demo.openconext.org/

- Click Login
 - DN login: cn=admin,dc=surfconext,dc=nl
 - Password: c0n3xt
 - Click Authenticate

# Validating SAML2 metadata

SAML2 metadata can be verified using the xmllint command line tool.  In order to use it, you need the relevant XML schema definitions.  

Create the directory `/opt/xml`

Download the following files: 
```
wget http://docs.oasis-open.org/security/saml/v2.0/saml-schema-metadata-2.0.xsd
wget http://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd
wget http://www.w3.org/TR/2002/REC-xmldsig-core-20020212/xmldsig-core-schema.xsd
wget http://www.w3.org/TR/2002/REC-xmlenc-core-20021210/xenc-schema.xsd
wget http://www.w3.org/2001/xml.xsd
```

Create an XML catalog file: 

```
xmlcatalog --create > catalog
xmlcatalog --noout --add uri http://docs.oasis-open.org/security/saml/v2.0/saml-schema-metadata-2.0.xsd file:///opt/xml/saml-schema-metadata-2.0.xsd catalog
xmlcatalog --noout --add uri http://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd file:///opt/xml/saml-schema-assertion-2.0.xsd catalog
xmlcatalog --noout --add uri http://www.w3.org/TR/2002/REC-xmldsig-core-20020212/xmldsig-core-schema.xsd file:///opt/xml/xmldsig-core-schema.xsd catalog
xmlcatalog --noout --add uri http://www.w3.org/TR/2002/REC-xmlenc-core-20021210/xenc-schema.xsd file:///opt/xml/xenc-schema.xsd catalog
xmlcatalog --noout --add uri http://www.w3.org/2001/xml.xsd file:///opt/xml/xml.xsd catalog
```

Set the correct environment variable:

`export XML_CATALOG_FILES=/opt/xml/catalog`

If necessary, `set XML_DEBUG_CATALOG=1` to debug the catalog file and the locations of the schemas.

 
Do the actual validation:

`xmllint --noout --schema /opt/xml/saml-schema-metadata-2.0.xsd some_metadata_file.xml`