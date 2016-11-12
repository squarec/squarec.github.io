---
layout : post
title : "Samba LDAP and TLS"
category : homelab
tags : [intro, beginner, jekyll, tutorial]
---
{% include JB/setup %}
# Introduction
Build a bare-mental environment with on central LDAP server 
which provide user information for samba and unix
# Setup
The Homelab environment is consisted as:
* ESXi 6.0 
* Ubuntu 
* Windows 10
* FreeNAS 
* CenOS 

## Summary:

<table>
<tr> <td>VM</td><td>Version</td><td>function</td> </tr>
<tr> <td>UBUNTU</td><td>16.04TLS</td><td> Main linux server running LDAP</td> </tr>
<tr> <td>FREENAS</td><td>9.10</td><td> Main File server for home dir and SAMBA Sharing</td> </tr>
<tr> <td>Windows</td><td>10</td><td> Main windows app server</td> </tr>
<tr> <td>CentOS</td><td>5.8</td><td>Test Purpose</td> </tr>
</table>

## Purpose
* LDPA on Ubuntu for account central control.
* Ubuntu is PDC to share LDAP info fenu No modifier (work as command)
or FreeNAS Samba Server
* FreeNAS provide NFS Home directory sharing and Samba Server
* FreeNAS is DC and join main PDC on Ubuntu to get LDAP info for Samba
* Unix-like machine use Ubuntu LDAP to get POSIX info and allow user login
* TODO: autofs is used to auto mount NFS share on each machine

----

# LDAP and SAMBA

## Reference
1. [Ubuntu doc: LDAP Server](https://help.ubuntu.com/lts/serverguide/openldap-server.html){:target="*blank"}

2. [Ubuntu doc: LDAP and Samba](https://help.ubuntu.com/lts/serverguide/samba-ldap.html){:target="*blank"}
 g  
## LDAP 
### Install LDAP software

`sudo apt install slapd ldap-utils`

### LDAP configure database structure

This is what the slapd-config database/DIT looks like

```
/etc/ldap/slapd.d/
    /etc/ldap/slapd.d/cn=config
    /etc/ldap/slapd.d/cn=config/cn=module{0}.ldif
    /etc/ldap/slapd.d/cn=config/cn=schema
    /etc/ldap/slapd.d/cn=config/cn=schema/cn={0}core.ldif
    /etc/ldap/slapd.d/cn=config/cn=schema/cn={1}cosine.ldif
    /etc/ldap/slapd.d/cn=config/cn=schema/cn={2}nis.ldif
    /etc/ldap/slapd.d/cn=config/cn=schema/cn={3}inetorgperson.ldif
    /etc/ldap/slapd.d/cn=config/cn=schema.ldif
    /etc/ldap/slapd.d/cn=config/olcBackend={0}hdb.ldif
    /etc/ldap/slapd.d/cn=config/olcDatabase={0}config.ldif
    /etc/ldap/slapd.d/cn=config/olcDatabase={-1}frontend.ldif
    /etc/ldap/slapd.d/cn=config/olcDatabase={1}hdb.ldif
    /etc/ldap/slapd.d/cn=config.ldif
```

### Modifying/Populating Database
Creating LDIF file like this:

```
adn: ou=People,dc=example,dc=com
objectClass: organizationalUnit
ou: People

dn: ou=Groups,dc=example,dc=com
objectClass: organizationalUnit
ou: Groups

dn: cn=miners,ou=Groups,dc=example,dc=com
objectClass: posixGroup
cn: miners
gidNumber: 5000

dn: uid=john,ou=People,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: john
sn: Doe
givenName: John
cn: John Doe
displayName: John Doe
uidNumber: 10000
gidNumber: 5000
userPassword: johnldap
gecos: John Doe
loginShell: /bin/bash
homeDirectory: /home/john
```

Add the content

``` ldapadd -x -D cn=admin,dc=example,dc=com -W -f add_content.ldif ```

Check the result

``` ldapsearch -x -LLL -b dc=example,dc=com 'uid=john' cn gidNumber ```

It's suggest to use [phpldapadmin](http://phpldapadmin.sourceforge.net/wiki/index.php/Main_Page){:target="*blank"}
to handle LDAP database

### User permission control
TBD

### TLS


