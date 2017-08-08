# Installation
## LDAP server
- Install yast ldap module with ``zypper in yast2-ldap-server``
- Open Yast and enable ``Network Services`` -> ``Authentication Server`` (use ``dc=local``)
- Install phpldapserver with ``zypper in phpldapadmin``
- Enable php5 for apache with ``a2enmod php`` and start apache with ``systemctl start apache2``
- Create a user in phpldapadmin ``localhost/phpldapadmin`` (you need to forward port 80 in Vagrant). Your login should be ``cn=Administrator,dc=local``
- Install ldap client with ``sudo zypper in openldap2-client``
- Setting password for this user with ``ldappasswd -xD "cn=Administrator,dc=local" -w 123456789 -S "cn=Christian Bruckmayer,ou=people,dc=local"``
- Use ldapsearch for testing e.g. ``ldapsearch -D cn=Administrator,dc=local -w 123456789 -b "OU=people,DC=local" -s sub "uid=cbruckmayer"``

## OBS
- set in options.yml
  - ldap_search_user: "cn=Administrator,dc=local"
  - ldap_search_auth: "123456789"
  - ldap_search_base: OU=people,DC=local
  - ldap_search_attr: uid
  - ldap_ssl: :off (because we're in development)

Restart OBS and try to login