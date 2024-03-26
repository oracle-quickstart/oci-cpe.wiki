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

## Change passwords

Note: RootDN and Admin passwords are independent 
Check the current RootDN:

`ldapsearch -LLL -Y EXTERNAL -H  ldapi:/// -b cn=config olcRootDN=cn=admin,dc=my,dc=company,dc=com dn olcRootDN olcRootPW`

Create new password hash:

```shell
NEW_PWD={{TYPE_NEW_PASSWORD_HERE}}

PWD_HASH=$(slappasswd -s ${NEW_PWD})
echo "Your password hash is \"${PWD_HASH}\"."
```

Update RootDN password:

```shell
ldapmodify -Y EXTERNAL -H ldapi:/// << E0F
dn: olcDatabase={1}mdb,cn=config
replace: olcRootPW
olcRootPW: ${PWD_HASH}
E0F
```

Change the Admin password:

```shell
OLD_PWD=admin

ldappasswd -h localhost -p 389 -x -D "cn=admin,dc=my,dc=company,dc=com" -w "${OLD_PWD}" -a "${OLD_PWD}" -s "${NEW_PWD}"
```

## Check Admin user and authenticate

```shell
ldapwhoami -vvv -H ldap://localhost -D "cn=admin,dc=example,dc=com" -x -W
```
