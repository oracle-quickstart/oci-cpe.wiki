## Test LDAP Connection from the terminal:

`ldapwhoami -H ldap:// -x`

If not logged, the expected output is `anonymous`

## Optional: Change configuration after deployment

Note that the deployment automatically configure the LDAP server to use dc=example,dc=com, auto-generate admin password and add test users

`sudo dpkg-reconfigure slapd`