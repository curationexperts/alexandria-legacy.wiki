LDAP server:  
ldap.curationexperts.com  
Relevant ldif files are in /etc/ldap.  
To review all entries in the LDAP server:
```
sudo ldapsearch -x -b dc=dce,dc=com
```
For demo purposes, use:  
* Metadata Admin: m_admin1  
* Rights Admin: r_admin1  
* Both Metadata and Rights Admin: brian  
* No Admin groups: dennis  
