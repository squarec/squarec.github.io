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
* Ubuntu is PDC to share LDAP info for FreeNAS Samba Server
* FreeNAS provide NFS Home directory sharing and Samba Server
* FreeNAS is DC and join main PDC on Ubuntu to get LDAP info for Samba
* Unix-like machine use Ubuntu LDAP to get POSIX info and allow user login
* TODO: autofs is used to auto mount NFS share on each machine

----

# LDAP and SAMBA

## Reference
[Ubuntu doc: LDAP and Samba](https://help.ubuntu.com/lts/serverguide/samba-ldap.html){:target="_blank"}

## LDAP 

    sudo apt install samba smbldap-tools
    
 
