# Integration Active Directory

Vault allows to be integrated into environment using existing LDAP by configuring 'ldap' auth method. It avoids to duplicate the user/password configuration in multiple places.

The mapping of groups and users in LDAP to Vault policies is managed by using the 'users/' and 'groups/' paths.

## Configuration

1- Enable the ldap auth method:

```bash
vault auth enable ldap
```

2- Configure the connection details for our LDAP server:

check the following URL for more details on the parameters : <https://developer.hashicorp.com/vault/docs/auth/ldap>

(fill the 'bindpass' field with the appropriate password)

```bash
vault write auth/ldap/config url="ldap://ad.unil.ch" \
   userattr=sAMAccountName \
   userdn="DC=ad,DC=unil,DC=ch" \
   groupdn=" OU=Security Groups,OU=DCSR,OU=Dept,DC=ad,DC=unil,DC=ch" \
   groupfilter="(&(objectClass=group)(member:1.2.840.113556.1.4.1941:={{.UserDN}}))" \
   groupattr="cn" \
   binddn=" CN=Vault AD Service Account,OU=Service Account,OU=DCSR,OU=Dept,DC=ad,DC=unil,DC=ch" \
   bindpass="*************************" \
   insecure_tls=true
```

3- Create an admin policy

```bash
tee dcsr-vault-admin-policy.hcl <<EOF
# Read system health check
path "sys/health"
{
  capabilities = ["read", "sudo"]
}

# Create and manage ACL policies broadly across Vault

# List existing policies
path "sys/policies/acl"
{
  capabilities = ["list"]
}

# Create and manage ACL policies
path "sys/policies/acl/*"
{
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}

# Enable and manage authentication methods broadly across Vault

# Manage auth methods broadly across Vault
path "auth/*"
{
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}

# Create, update, and delete auth methods
path "sys/auth/*"
{
  capabilities = ["create", "update", "delete", "sudo"]
}

# List auth methods
path "sys/auth"
{
  capabilities = ["read"]
}

# Enable and manage the key/value secrets engine at `kv/` path

# List, create, update, and delete key/value secrets
path "kv/*"
{
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}

# List, create, update, and delete transit secrets
path "transit/*"
{
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}

# Manage secrets engines
path "sys/mounts/*"
{
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}

# List existing secrets engines.
path "sys/mounts"
{
  capabilities = ["read"]
}
EOF
```

then

```bash
cat dcsr-vault-admin-policy.hcl | vault policy write dcsr-vault-admin -
```

4- Configure mapping between LDAP groups and Vault policy

```bash
vault write auth/ldap/groups/dcsr-vault-admins-g policies=dcsr-vault-admin
```