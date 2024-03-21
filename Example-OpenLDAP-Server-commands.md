# Terminal commands

## Test LDAP Connection from the terminal:

`ldapwhoami -H ldap:// -x`

If not logged, the expected output is `anonymous`

## Check the Configuration provisioned

`slapcat`

## Optional: Change configuration after deployment

Note that the deployment automatically configure the LDAP server to use dc=example,dc=com, auto-generate admin password and add test users

`sudo dpkg-reconfigure slapd`

## View RootDN

`ldapsearch -H ldapi:/// -Y EXTERNAL -b "cn=config" -LLL -Q | grep olcRootDN:`

## Check the generated admin password

`ldapwhoami -x -D cn=admin,dc=example,dc=com -W`

