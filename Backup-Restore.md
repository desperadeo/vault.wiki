# Backup / Restore

## Official Procedures

### Backup

<https://developer.hashicorp.com/vault/tutorials/standard-procedures/sop-backup>

### Restore

<https://developer.hashicorp.com/vault/tutorials/standard-procedures/sop-restore>

## DCSR Procedure

## Create snapshot

Vault backup snapshots are encrypted and stored on each nodes in `/backups`

If the folder does not exist, create it using the following command

```bash
install -d -o vault -g vault -m 600 /backups
```

### Data snapshots for recovery

Integrated Storage (Raft) provides an interface to take snapshots of its data. These snapshots can be used later to restore data if it ever becomes necessary.

### Take a snapshot

Connect to one of your active vault nodes, then run

```bash
vault operator raft snapshot save /backups/vault-snapshot-$(date +'%Y%m%d-%H%M%S').snapshot
```

This will take the snapshot using a consistent mode that forwards the request to the cluster leader, and the leader will verify it is still in power before taking the snapshot.

You can list member to check who's the cluster leader using the following command

```bash
vault operator raft list-peers
```

If no error message occurred, you should now have a file listed in your backup directory directory `/backups`

```bash
vault-snapshot-20230822-082324.snapshot
```

> **NOTE**: Built-in automated snapshots require Vault Enterprise 1.6.0 or later, thus, for the community edition, you'll have to manually program a cron job in order to automatically backup your vault data. [Check cron section below](#Cron job backup)

### Simulate loss of data

This will simulate the loss of data in your vault instance. This is assuming that you have already created a key/value at `infra-kv/test_delcred1` and a previous backup exist in `/backups/vault-snapshot-20230822-082324.snapshot`

First, verify that a secrets exists at `infra-kv/test_delcred1`.

```bash
vault kv get infra-kv/test_delcred1
```

Next, delete the secrets at `infra-kv/test_delcred1`.

```bash
vault kv metadata delete infra-kv/test_delcred1
```

Finally, verify that the data has been deleted.

```bash
vault kv get infra-kv/test_delcred1
```

Now, to restore your data, head to the [restore section](#Restore data from a snapshot)

## Restore data from a snapshot

First, recover the data by restoring the data found in `/backups/vault-snapshot-20230822-082324.snapshot`

```bash
vault operator raft snapshot restore /backups/vault-snapshot-20230822-082324.snapshot
```

Now, verify that the data has been recovered

```bash
vault kv get infra-kv/test_delcred1
```

REF:

- <https://developer.hashicorp.com/vault/tutorials/raft/raft-storage#data-snapshots-for-recovery>
- <https://medium.com/hashicorp-engineering/how-to-backup-a-hashicorp-vault-integrated-storage-cluster-with-minio-33b88399bf63>

## Cron job backup

Create script in `/usr/local/bin/vault_backup.sh`

```bash
#!/bin/bash

# Author: Mikael Doche
#
# This script is used to backup hashicorp vault
#

BACKUP_DEST="/backups"
KEEP_BACKUP_DAY="10"
VAULT_USER="vault"
VAULT_GROUP="vault"
LOGDIR="/var/log/vault"
LOGFILE="$LOGDIR/backup.log"
EXPORT_ENV_FILE="/root/.bash_profile"

if [ ! -e "$LOGDIR" ]; then
    install -d -o $VAULT_USER -g $VAULT_GROUP -m 700 $LOGDIR
fi

if [ ! -e "$LOGFILE" ]; then
    touch $LOGFILE
    chown $VAULT_USER:$VAULT_GROUP $LOGFILE
fi
echo "############## START VAULT BACKUP ##############" >> $LOGFILE 2>&1
echo "START: $(date +'%Y%m%d-%H%M%S')" >> $LOGFILE 2>&1
# Create BACKUP_DEST
if [ ! -e "$BACKUP_DEST" ]; then
    echo "Creating missing DEST $BACKUP_DEST folder" >> $LOGFILE 2>&1
    install -d -o $VAULT_USER -g $VAULT_GROUP -m 600 $BACKUP_DEST >> $LOGFILE 2>&1
fi

# This load VAULT export env
source $EXPORT_ENV_FILE > /dev/null 2>&1

# Check who's the leader
leader=$(vault operator raft list-peers -format=json | jq -r '.data.config.servers[] | select(.leader) | .address' | cut -d: -f1)
VAULT_ADDR=https://$leader:8200

# Create snapshot file
vault operator raft snapshot save $BACKUP_DEST/vault-snapshot-$(date +'%Y%m%d-%H%M%S').snapshot >> $LOGFILE 2>&1

# Clean older backups based on $KEEP_BACKUP_DAY value
# Make sure there is at least one backup
is_backups=$(ls -1 /backups/* 2> /dev/null | wc -l)
if [ "$is_backups" -le $KEEP_BACKUP_DAY ]; then
    echo "No backup to delete" >> $LOGFILE 2>&1
else
    if [ "$is_backups" -ge 2 ]; then
        # As long as there's more than 1 backup, then purge old backups
        echo "Cleaning up old backups" >> $LOGFILE 2>&1
        find $BACKUP_DEST/ -mtime +$KEEP_BACKUP_DAY -name "vault-snapshot-*.snapshot" -exec rm {} \; >> $LOGFILE 2>&1
    else
        echo "No backup to delete" >> $LOGFILE 2>&1
    fi
fi

echo "END: $(date +'%Y%m%d-%H%M%S')" >> $LOGFILE 2>&1
echo "############## END VAULT BACKUP ##############" >> $LOGFILE 2>&1
```

> **NOTE**: This script is using `jq`, make sure `jq`is installed `yum install -y jq`

Make it executable

```bash
chmod +x /usr/local/bin/vault_backup.sh
```

Make sure that `/root/.bash_profile` that contain vault variables exist. Here we are copying it from our logged user which is `super` and that has the corresponding variables

```bash
cp ~/.bash_profile /root/.bash_profile
```

Create cron job in `/etc/cron.d/vault-backup.cron` with the following content

```bash
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root

0 0 * * * root /usr/local/bin/vault_backup.sh >/dev/null 2>&1
```

Now test that the backup script is working by running it

```bash
/usr/local/bin/vault_backup.sh
```

Then check that you have snapshot file in your backup location

```bash
ls -al /backups
```