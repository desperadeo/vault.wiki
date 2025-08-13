# Build PKI

Reference : https://developer.hashicorp.com/vault/tutorials/secrets-management/pki-engine

## Requirements

|Parameter|Value|
|:--------:|:--------:|
|Organization (O)|DCSR|
|Organization Unit (OU)|DCSR Infra|
|Country (C)|CH|
|State (S)|Vaud|
|Locality (L)|Lausanne|
|Root CA Common Name|DCSR Infra Root CA|
|Root CA Issuer Name|DCSR-Infra-Root|
|Intermediate CA Common Name|DCSR Infra Intermediate CA|
|Intermediate CA Issuer Name|DCSR-Infra-Intermediate|
|PKI mount name|pki-infra|
|PKI mount role|issuer-dcsr-infra|
|Intermediate CA Certificate TTL|43800h (5 years)|
|Leaf Certificate TTL|26280h (3 years)|



## Build Root CA

First, we are going to create the Root CA in a distinct Vault instance.

1. Enable the PKI secrets engine:
```bash
vault secrets enable -path=pki-infra pki
```

2. Increase the TTL by tuning the secrets engine. The default value of 30 days may be too short, so increase it to 10 years:
```bash
vault secrets tune -max-lease-ttl=87600h pki-infra
```

Note that individual roles can restrict this value to be shorter on a per-certificate basis. This just configures the global maximum for this secrets engine.

3. Configure a CA certificate and private key. Vault can accept an existing key pair, or it can generate its own self-signed root. In general, we recommend maintaining your root CA outside of Vault and providing Vault a signed intermediate CA:
```bash
vault write -field=certificate pki-infra/root/generate/internal \
   common_name="DCSR Infra Root CA" \
   ou="DCSR infra" organization="DCSR" country="CH" locality="Lausanne" province="Vaud" issuer_name="DCSR-Infra-Root" \
   ttl=87600h > vault-ca-cert.pem
``` 

The private key is safely stored internally in Vault.

4. Update the CRL location and issuing certificates. These values can be updated in the future.
```bash
vault write pki-infra/config/urls \
   issuing_certificates="https://infra-vault-ca.dcsr.unil.ch:8200/v1/pki-infra/ca" \
   crl_distribution_points="https://infra-vault-ca.dcsr.unil.ch:8200/v1/pki-infra/crl"
```

Example output:
```
Key                        Value
---                        -----
crl_distribution_points    [https://infra-vault-ca.dcsr.unil.ch:8200/v1/pki/crl]
enable_templating          false
issuing_certificates       [https://infra-vault-ca.dcsr.unil.ch:8200/v1/pki/ca]
ocsp_servers               []
```

5. Configure a role that maps a name in Vault to a procedure for generating a certificate. When users or machines generate credentials, they are generated against this role:
```bash
vault write pki-infra/roles/issuer-dcsr-infra \
   issuer_ref="$(vault read -field=default pki-infra/config/issuers)" \
   allowed_domains="dcsr.unil.ch" \
   allow_subdomains=true \
   allow_any_name=true \
   max_ttl="43800h" \
   ttl="17520h" \
   ou="DCSR Infra" \
   organization="DCSR" \
   province="Vaud" \
   locality="Lausanne" \
   country="CH"
```

Sucessfull output example:
```
Key                                   Value
---                                   -----
allow_any_name                        true
allow_bare_domains                    false
allow_glob_domains                    false
allow_ip_sans                         true
allow_localhost                       true
allow_subdomains                      true
allow_token_displayname               false
allow_wildcard_certificates           true
allowed_domains                       [dcsr.unil.ch]
allowed_domains_template              false
allowed_other_sans                    []
allowed_serial_numbers                []
allowed_uri_sans                      []
allowed_uri_sans_template             false
allowed_user_ids                      []
basic_constraints_valid_for_non_ca    false
client_flag                           true
cn_validations                        [email hostname]
code_signing_flag                     false
country                               [CH]
email_protection_flag                 false
enforce_hostnames                     true
ext_key_usage                         []
ext_key_usage_oids                    []
generate_lease                        false
issuer_ref                            11cdd9f3-6d9c-a21f-54e6-8d0f04fd8fe0
key_bits                              2048
key_type                              rsa
key_usage                             [DigitalSignature KeyAgreement KeyEncipherment]
locality                              [Lausanne]
max_ttl                               43800h
no_store                              false
not_after                             n/a
not_before_duration                   30s
organization                          [DCSR]
ou                                    [DCSR Infra]
policy_identifiers                    []
postal_code                           []
province                              [Vaud]
require_cn                            true
server_flag                           true
signature_bits                        256
street_address                        []
ttl                                   17520h
use_csr_common_name                   true
use_csr_sans                          true
use_pss                               false
```

### Usage

After the secrets engine is configured and a user/machine has a Vault token with the proper permission, it can generate credentials.

Generate a new credential by writing to the /issue endpoint with the name of the role:
```
vault write pki-infra/issue/issuer-dcsr-infra \
   common_name="r-vault-n1.dcsr.unil.ch" \
   alt_names="r-vault-n1.ad.unil.ch,10.128.1.91"
```

The output will include a dynamically generated private key and certificate which corresponds to the given role and expires in 730 days (as dictated by our role definition). The issuing CA and trust chain is also returned for automation simplicity.

## Build intermediate CA

Now, you are going to create an intermediate CA using the root CA you created in the previous step.

1. First, enable the pki secrets engine :
```bash
vault secrets enable -path=pki-infra pki
```

Successful output example:
```
Success! Enabled the pki secrets engine at: pki-infra/
```

2. Tune the `pki-infra` secrets engine to issue certificates with a maximum time-to-live (TTL) of 87600 hours (10 years) :
```bash
vault secrets tune -max-lease-ttl=87600h pki-infra
```

Successful output example:
```
Success! Tuned the secrets engine at: pki-infra/
```

3. Execute the following command to generate an intermediate and save the CSR as pki_intermediate.csr :
```
vault write -format=json pki-infra/intermediate/generate/internal \
     common_name="DCSR Infra Intermediate CA" \
     ou="DCSR Infra" \
     organization="DCSR" \
     country="CH" \
     locality="Lausanne" \
     province="Vaud" \
     ttl=87600h \
     issuer_name="DCSR-Infra-Root" \
     | jq -r '.data.csr' > pki_intermediate.csr
```

This command is expected to produce no output.

4. (to perform on the Vault instance hosting the Root CA) Sign the intermediate certificate with the root CA private key, and save the generated certificate as intermediate.cert.pem.

```
vault write -format=json pki-infra/root/sign-intermediate \
     issuer_ref="$(vault read -field=default pki-infra/config/issuers)" \
     csr=@pki_intermediate.csr \
     format=pem_bundle ttl="43800h" \
     | jq -r '.data.certificate' > intermediate-cert.pem
```

This command is expected to produce no output.

5. Once the CSR is signed and the root CA returns a certificate, it can be imported back into Vault.

```
vault write pki-infra/intermediate/set-signed certificate=@intermediate-cert.pem
```

Successful output example:
```
WARNING! The following warnings were returned from Vault:

  * This mount hasn't configured any authority information access (AIA)
  fields; this may make it harder for systems to find missing certificates
  in the chain or to validate revocation status of certificates. Consider
  updating /config/urls or the newly generated issuer with this information.

Key                 Value
---                 -----
existing_issuers    <nil>
existing_keys       <nil>
imported_issuers    [4d865c22-acbf-3d1f-8c75-f337e10c5925 8a57b876-87e9-9360-9c65-7d01879d42d5]
imported_keys       <nil>
mapping             map[4d865c22-acbf-3d1f-8c75-f337e10c5925:48c0662f-5cad-e15b-a8ac-eae51be667b6 8a57b876-87e9-9360-9c65-7d01879d42d5:]
```

6. Update the CRL location and issuing certificates. These values can be updated in the future.

```bash
vault write pki-infra/config/urls \
   issuing_certificates="https://infra-vault.dcsr.unil.ch/v1/pki-infra/ca" \
   crl_distribution_points="https://infra-vault.dcsr.unil.ch/v1/pki-infra/crl"
```

Successfull output example:

```shell
Key                        Value
---                        -----
crl_distribution_points    [https://infra-vault.dcsr.unil.ch/v1/pki/crl]
enable_templating          false
issuing_certificates       [https://infra-vault.dcsr.unil.ch/v1/pki/ca]
ocsp_servers               []
```

## Create a role

A role is a logical name that maps to a policy used to generate those credentials. It allows configuration parameters to control certificate common names, alternate names, the key uses that they are valid for, and more.

In this step, you are going to create a role named `issuer-dcsr-infra`.

```
vault write pki-infra/roles/issuer-dcsr-infra \
     issuer_ref="$(vault read -field=default pki-infra/config/issuers)" \
     allowed_domains="dcsr.unil.ch" \
     allow_subdomains=true \
     allow_any_name=true \
     max_ttl="17520h" \
     ttl="8760h" \
     key_type="ed25519" \
     ou="DCSR Infra" \
     organization="DCSR" \
     province="Vaud" \
     locality="Lausanne" \
     country="CH"
```     

Successful output example:
```
Key                                   Value
---                                   -----
allow_any_name                        true
allow_bare_domains                    false
allow_glob_domains                    false
allow_ip_sans                         true
allow_localhost                       true
allow_subdomains                      true
allow_token_displayname               false
allow_wildcard_certificates           true
allowed_domains                       [dcsr.unil.ch]
allowed_domains_template              false
allowed_other_sans                    []
allowed_serial_numbers                []
allowed_uri_sans                      []
allowed_uri_sans_template             false
allowed_user_ids                      []
basic_constraints_valid_for_non_ca    false
client_flag                           true
cn_validations                        [email hostname]
code_signing_flag                     false
country                               [CH]
email_protection_flag                 false
enforce_hostnames                     true
ext_key_usage                         []
ext_key_usage_oids                    []
generate_lease                        false
issuer_ref                            62b525f0-a2a9-9664-5040-5b677e5db4c6
key_bits                              0
key_type                              ed25519
key_usage                             [DigitalSignature KeyAgreement KeyEncipherment]
locality                              [Lausanne]
max_ttl                               17520h
no_store                              false
not_after                             n/a
not_before_duration                   30s
organization                          [DCSR]
ou                                    [DCSR Infra]
policy_identifiers                    []
postal_code                           []
province                              [Vaud]
require_cn                            true
server_flag                           true
signature_bits                        0
street_address                        []
ttl                                   8760h
use_csr_common_name                   true
use_csr_sans                          true
use_pss                               false
```

## Request a certificate

Keep certificate lifetimes short to align with Vault's philosophy of short-lived secrets.

Execute the following command to request a new certificate for the `dcsr.unil.ch` domain based on the `issuer-dcsr-infra` role.

```
vault write pki-infra/issue/issuer-dcsr-infra common_name="awx.dcsr.unil.ch" alt_names="r-awx-prod.ad.unil.ch,10.128.1.50" ttl="24h"

Key                 Value
---                 -----
certificate         -----BEGIN CERTIFICATE-----
MIIDwzCCAqugAwIBAgIUTQABMCAsXjG6ExFTX8201xKVH4IwDQYJKoZIhvcNAQEL
BQAwGjEYMBYGA1UEAxMPd3d3LmV4YW1wbGUuY29tMB4XDTE4MDcyNDIxMTMxOVoX
             ...

-----END CERTIFICATE-----
issuing_ca          -----BEGIN CERTIFICATE-----
MIIDQTCCAimgAwIBAgIUbMYp39mdj7dKX033ZjK18rx05x8wDQYJKoZIhvcNAQEL
             ...

-----END CERTIFICATE-----
private_key         -----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAte1fqy2Ekj+EFqKV6N5QJlBgMo/U4IIxwLZI6a87yAC/rDhm
W58liadXrwjzRgWeqVOoCRr/B5JnRLbyIKBVp6MMFwZVkynEPzDmy0ynuomSfJkM
             ...

-----END RSA PRIVATE KEY-----
private_key_type    rsa
serial_number       4d:00:01:30:20:2c:5e:31:ba:13:11:53:5f:cd:b4:d7:12:95:1f:82
```

The response has the PEM-encoded private key, key type and certificate serial number.

> Tip
> A certificate can be renewed at any time by issuing a new certificate with the same CN. The prior certificate will remain valid through its time-to-live value unless explicitly revoked.
