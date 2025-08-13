# Vault with integrated storage deployment guide

This deployment guide describes the required steps to manually install and configure a single Hashicorp Vault Cluster within DCSR infrastructure.
The solution is deployed on virtual machines (VMs) running a Redhat-based Linux distribution.

## Machine Inventory

VM Name | Operating System | IP Adress | FQDN | DNS Alias |
-- | -- | -- | -- | -- |
r-vault-ca | Red Hat Linux 9 | 10.128.1.90 | r-vault-ca.dcsr.unil.ch | infra-vault-ca.dcsr.unil.ch |
r-vault-n1 | Red Hat Linux 9 | 10.128.1.91 | r-vault-n1.dcsr.unil.ch | vault-1.dcsr.unil.ch |
r-vault-n2 | Red Hat Linux 9 | 10.128.1.92 | r-vault-n2.dcsr.unil.ch | vault-2.dcsr.unil.ch |
r-vault-n3 | Red Hat Linux 9 | 10.128.1.93 | r-vault-n3.dcsr.unil.ch | vault-3.dcsr.unil.ch |

## Install Vault

Pre-built Vault packages are available from the HashiCorp Linux Repository. In addition to the installing the Vault binary, the official package also seeds Vault a systemd service unit and a local vault user account under which the service will be run.

> :warning: **_To proceed on each node_**

### Install yum-config-manager to manage the repositories

```bash
sudo dnf install -y yum-utils
```

### Add the official HashiCorp Linux repository

```bash
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
```

### Install Vault packages

```bash
sudo dnf -y install vault
```

## Configure Firewalld

```bash
sudo firewall-cmd --zone=public --add-port=8200/tcp --permanent
sudo firewall-cmd --zone=public --add-port=8201/tcp --permanent
sudo firewall-cmd --reload
```

## Prepare TLS certificates

> :note: **NOTE**: The installation package generates a self-signed TLS certificate for use by the Vault service to secure intra-cluster communication. While these certificates are usable for experimenting with getting Vault up and running, HashiCorp strongly recommends replacing them with certificates generated and signed by an appropriate CA.
> :warning: **_To proceed on each node_**

### Generate the TLS certificates from the Certificate Autority machine (DCSR Root CA)

```bash
sudo vault write pki/issue/issuer common_name="r-vault-n1.dcsr.unil.ch" alt_names="r-vault-n1,r-vault-n1.ad.unil.ch,vault-1.dcsr.unil.ch,10.128.1.91"
sudo vault write pki/issue/issuer common_name="r-vault-n2.dcsr.unil.ch" alt_names="r-vault-n2,r-vault-n2.ad.unil.ch,vault-2.dcsr.unil.ch,10.128.1.92"
sudo vault write pki/issue/issuer common_name="r-vault-n3.dcsr.unil.ch" alt_names="r-vault-n3,r-vault-n3.ad.unil.ch,vault-3.dcsr.unil.ch,10.128.1.93"
```

> :warning: <script_to_generate_the_differnt_file_from_the_command_output>

### Name the different components and move them to the appropriate directory on the 3 nodes

`/opt/vault/tls/vault-cert.pem` --> Vault TLS certificate

`/opt/vault/tls/vault-key.pem` --> Private key of the Vault TLS certificate

`/opt/vault/tls/vault-ca.pem` --> Certificate of the CA root which signed the Vault TLS certificate

### Set the file ownership of the CA and certificates to be owned by root

```bash
sudo chown root:root /opt/vault/tls/vault-cert.pem /opt/vault/tls/vault-ca.pem
```

### Set the file permissions of the CA and certificate files to be world-readable

```bash
sudo chmod 0644 /opt/vault/tls/vault-cert.pem /opt/vault/tls/vault-ca.pem
```

### Set the file group ownership of the private key to allow the Vault service to read the file

```bash
sudo chown :vault /opt/vault/tls/vault-key.pem 
```

### Set the file permissions of the private key to be readable only by the Vault service

```bash
sudo chmod 0640 /opt/vault/tls/vault-key.pem 
```

## Configure Vault

Vault may be configured by editing the /etc/vault.d/vault.hcl file included with the installation package.

## Base configuration

The core required configuration values for Vault are `cluster_addr`, `api_addr`, and `listener`.
The configuration below tells vault to advertise its local IPv4 address for internal communication, and to listen to TCP port 8200 on all network interfaces using the TLS configuration files specified.
The configuration also sets `disable_mlock` to `true`, which is strongly recommended for the Integrated Storage backend to avoid out-of-memory errors.

### Create the configuration file

On each node, create the file `/etc/vault.d/vault.hcl` according the below contents :

> Node 1 : vault-1.dcsr.unil.ch

```shell
#======================#
# Node 1 Configuration #
#======================#

#------------------#
# General Settings #
#------------------#
cluster_addr  = "https://vault-1.dcsr.unil.ch:8201"
api_addr      = "https://vault-1.dcsr.unil.ch:8200"
ui            = true
disable_mlock = true
log_level     = "info"
disable_cache = true
cluster_name  = "DCSR Infra Vault"

#--------------------------#
# Storage Backend Settings #
#--------------------------#
storage "raft" {
  path = "/opt/vault/raft"
  node_id = "vault-1"
  retry_join
  {
      leader_api_addr         = "https://vault-2.dcsr.unil.ch:8200"
      leader_ca_cert_file     = "/opt/vault/tls/vault-ca.pem"
      leader_client_cert_file = "/opt/vault/tls/vault-cert.pem"
      leader_client_key_file  = "/opt/vault/tls/vault-key.pem"
  }
  retry_join
  {
      leader_api_addr         = "https://vault-3.dcsr.unil.ch:8200"
      leader_ca_cert_file     = "/opt/vault/tls/vault-ca.pem"
      leader_client_cert_file = "/opt/vault/tls/vault-cert.pem"
      leader_client_key_file  = "/opt/vault/tls/vault-key.pem"
  }
}

#-------------------------#
# HTTPS listener settings #
#-------------------------#
listener "tcp" {
  address            = "0.0.0.0:8200"
  tls_cert_file      = "/opt/vault/tls/vault-cert.pem"
  tls_key_file       = "/opt/vault/tls/vault-key.pem"
  tls_client_ca_file = "/opt/vault/tls/vault-ca.pem"
}
```

> Node 2 : vault-2.dcsr.unil.ch

```shell
#======================#
# Node 2 Configuration #
#======================#

#------------------#
# General Settings #
#------------------#
cluster_addr  = "https://vault-2.dcsr.unil.ch:8201"
api_addr      = "https://vault-2.dcsr.unil.ch:8200"
ui            = true
disable_mlock = true
log_level     = "info"
disable_cache = true
cluster_name  = "DCSR Infra Vault"

#--------------------------#
# Storage Backend Settings #
#--------------------------#
storage "raft" {
  path = "/opt/vault/raft"
  node_id = "vault-2"
  retry_join
  {
      leader_api_addr         = "https://vault-1.dcsr.unil.ch:8200"
      leader_ca_cert_file     = "/opt/vault/tls/vault-ca.pem"
      leader_client_cert_file = "/opt/vault/tls/vault-cert.pem"
      leader_client_key_file  = "/opt/vault/tls/vault-key.pem"
  }
  retry_join
  {
      leader_api_addr         = "https://vault-3.dcsr.unil.ch:8200"
      leader_ca_cert_file     = "/opt/vault/tls/vault-ca.pem"
      leader_client_cert_file = "/opt/vault/tls/vault-cert.pem"
      leader_client_key_file  = "/opt/vault/tls/vault-key.pem"
  }
}

#-------------------------#
# HTTPS listener settings #
#-------------------------#
listener "tcp" {
  address            = "0.0.0.0:8200"
  tls_cert_file      = "/opt/vault/tls/vault-cert.pem"
  tls_key_file       = "/opt/vault/tls/vault-key.pem"
  tls_client_ca_file = "/opt/vault/tls/vault-ca.pem"
}
```

> Node 3 : vault-3.dcsr.unil.ch

```shell
#======================#
# Node 3 Configuration #
#======================#

#------------------#
# General Settings #
#------------------#
cluster_addr  = "https://vault-3.dcsr.unil.ch:8201"
api_addr      = "https://vault-3.dcsr.unil.ch:8200"
ui            = true
disable_mlock = true
log_level     = "info"
disable_cache = true
cluster_name  = "DCSR Infra Vault"

#--------------------------#
# Storage Backend Settings #
#--------------------------#
storage "raft" {
  path = "/opt/vault/raft"
  node_id = "vault-3"
  retry_join
  {
      leader_api_addr         = "https://vault-1.dcsr.unil.ch:8200"
      leader_ca_cert_file     = "/opt/vault/tls/vault-ca.pem"
      leader_client_cert_file = "/opt/vault/tls/vault-cert.pem"
      leader_client_key_file  = "/opt/vault/tls/vault-key.pem"
  }
  retry_join
  {
      leader_api_addr         = "https://vault-2.dcsr.unil.ch:8200"
      leader_ca_cert_file     = "/opt/vault/tls/vault-ca.pem"
      leader_client_cert_file = "/opt/vault/tls/vault-cert.pem"
      leader_client_key_file  = "/opt/vault/tls/vault-key.pem"
  }
}

#-------------------------#
# HTTPS listener settings #
#-------------------------#
listener "tcp" {
  address            = "0.0.0.0:8200"
  tls_cert_file      = "/opt/vault/tls/vault-cert.pem"
  tls_key_file       = "/opt/vault/tls/vault-key.pem"
  tls_client_ca_file = "/opt/vault/tls/vault-ca.pem"
}
```

## Create the 'raft' storage directory

On each node, create the storage directory for raft storage :

```bash
sudo mkdir /opt/vault/raft
sudo chown vault:vault /opt/vault/raft
```

### Set environment variables

On each node, create the file `/etc/profile.d/vault.sh` with the following content :

```shell
cat <<EOF | sudo tee /etc/profile.d/vault.sh
export VAULT_ADDR=https://$(hostname):8200
export VAULT_CACERT=/opt/vault/tls/vault-ca.pem
export CA_CERT=\`cat /opt/vault/tls/vault-ca.pem\`
EOF
```

## Start Vault

### Start Vault as a service

On each node, execute the following commands :

```shell
sudo systemctl enable --now vault.service
```

### Check Vault status

```bash
vault status
```

Example of output :

```shell
Key                Value
---                -----
Seal Type          shamir
Initialized        false
Sealed             true
Total Shares       0
Threshold          0
Unseal Progress    0/0
Unseal Nonce       n/a
Version            1.18.4
Build Date         2025-01-29T13:57:54Z
Storage Type       raft
HA Enabled         true
```

### Initialize Vault

On the node 1 (vault-1.dcsr.unil.ch), initialize Vault with the following command :

```bash
vault operator init -key-shares=3 -key-threshold=2
```

Example of output :

```shell
Unseal Key 1: SIucFdTbu9IbxJwHPoCvSCrZuy6QRqv4b+FlwuCJPbOb
Unseal Key 2: 5ZSdFlGFH7h8VsbPE7oAnrqZ4z01ROgOhBJvHic4XhXV
Unseal Key 3: TNj9tkza1pKAKgJ3cblECgbq58echDsuKMmCZ4lQORzS

Initial Root Token: hvs.NmRbtjIlVDbeycmvRXgtKetg

Vault initialized with 3 key shares and a key threshold of 2. Please securely
distribute the key shares printed above. When the Vault is re-sealed,
restarted, or stopped, you must supply at least 2 of these keys to unseal it
before it can start servicing requests.

Vault does not store the generated root key. Without at least 2 keys to
reconstruct the root key, Vault will remain permanently sealed!

It is possible to generate new unseal keys, provided you have a quorum of
existing unseal keys shares. See "vault operator rekey" for more information.
```

> :warning: **NOTE**: It is vitally important to keep and store unseal keys securely

### Unseal Vault

On each node, unseal Vault by supplying 2 out of these 3 unseal keys :

```bash
vault operator unseal SIucFdTbu9IbxJwHPoCvSCrZuy6QRqv4b+FlwuCJPbOb         ### Replace by your unseal key ###
vault operator unseal RIucFdTbu9IbxJwHPoCvSCrZuy6QRqv4b+FlwuCJPbOa.        ### Replace by your unseal key ###
```

Chech the vault status

```bash
vault status
```

Example of output :

```shell
Key                     Value
---                     -----
Seal Type               shamir
Initialized             true
Sealed                  false
Total Shares            3
Threshold               2
Version                 1.18.4
Build Date              2025-01-29T13:57:54Z
Storage Type            raft
Cluster Name            DCSR Infra Vault
Cluster ID              db1f32c1-c46b-a826-2f29-e7ab723ce553
HA Enabled              true
HA Cluster              n/a
HA Mode                 standby
Active Node Address     <none>
Raft Committed Index    32
Raft Applied Index      32
```

### Login Vault

Use the provided root token to authentificate to the Vault cluster :

```bash
vault login hvs.NmRbtjIlVDbeycmvRXgtKetg
```

Example of output :

```shell
Success! You are now authenticated. The token information displayed below
is already stored in the token helper. You do NOT need to run "vault login"
again. Future Vault requests will automatically use this token.

Key                  Value
---                  -----
token                hvs.MmRbtjIlVDbeycmvRXgtKetg
token_accessor       ztJldjTYdhDaMtIuRDbGdExM
token_duration       ∞
token_renewable      false
token_policies       ["root"]
identity_policies    []
policies             ["root"]
```

### Check the cluster's raft status

```bash
vault operator raft list-peers
```

Example of output :

```shell
Node       Address                      State       Voter
----       -------                      -----       -----
vault-1    vault-1.dcsr.unil.ch:8201    leader      true
vault-2    vault-2.dcsr.unil.ch:8201    follower    true
vault-3    vault-3.dcsr.unil.ch:8201    follower    true
```

### Simulate a failure on a node

In our example, the node1 is currently the active node (leader) of the Vault cluster.

On the node1, execute the following command :

```bash
vault operator step-down
```

Check the cluster's raft status :

```bash
vault operator raft list-peers
```

Example of ouput :

```shell
Node      Address                           State       Voter
----      -------                           -----       -----
vault1    infra-vault1.dcsr.unil.ch:8201    follower    true
vault2    infra-vault2.dcsr.unil.ch:8201    leader      true
vault3    infra-vault3.dcsr.unil.ch:8201    follower    true
```
