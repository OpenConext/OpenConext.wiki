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
