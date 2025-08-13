# AWX Integration

## Create an approle

```
vault auth enable approle
```

## Create a specific Vault policy

```
vault policy write awx-policy -<<EOF
path "kv/data/Automation/Prod/AWX/*" {
  capabilities = ["read", "list"]
}
EOF
```

```
vault write auth/approle/role/approle-awx policies="awx-policy"
```

```
vault read -format=json auth/approle/role/approle-awx/role-id | jq -r ".data.role_id"
vault write -f -format=json auth/approle/role/approle-awx/secret-id | jq -r ".data.secret_id"
```