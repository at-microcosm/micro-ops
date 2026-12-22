# micro-ops

ansible stuff for [microcosm](https://microcosm.blue) infrastructure.

[`legacy/`](./legacy/) has the old playbooks


## hacking

- copy [`secrets.example.yml`](./secrets.example.yml) to `secrets.yml` and edit
- review top-level configs at [`inventory/group_vars/all.yml`](./inventory/group_vars/all.yml)


## hubble

atproto mirror / getRepo offload. [hubble source](https://tangled.org/microcosm.blue/hubble)

- main config: [`inventory/group_vars/hubble.yml`](./inventory/group_vars/hubble.yml)
- per-host config in [`inventory/host_vars/`](./inventory/host_vars/)
- playbook: [`playbooks/hubble.yml`](./playbooks/hubble.yml)

```bash
ansible-playbook -e @secrets.yml playbooks/hubble.yml

# builds are skipped unless the source repo changed; to force:
ansible-playbook -e @secrets.yml -e force_build=1 playbooks/hubble.yml

# limit to one host:
ansible-playbook -e @secrets.yml -l bridgy-hubble playbooks/hubble.yml

# deps + build only
ansible-playbook -l hubble-pi-01 --tags build playbooks/hubble.yml
```

setting `hubble_public_host` gets nginx + certbot TLS going in front.
`hubble_extra_public_hosts` (a list) adds more names for the same service on the same cert.

setting `hubble_storage_device` formats it as xfs (device msut be blank) and
mounts it at `hubble_storage_mount`.

setting `hubble_backup_enabled` turns on periodic rocksdb backups pushed to
object storage. the endpoint and credentials are per-host (host_vars), since
each host has its own bucket; everything else has a group default. each host
gets its own prefix within its bucket, named after its inventory name.


## lightrail

lightweight `com.atproto.sync.listReposByCollection`. [lightrail source](https://tangled.org/microcosm.blue/lightrail)

- main config: [`inventory/group_vars/lightrail.yml`](./inventory/group_vars/lightrail.yml)
- per-host config in [`inventory/host_vars/`](./inventory/host_vars/)
- playbook: [`playbooks/lightrail.yml`](./playbooks/lightrail.yml)

```bash
ansible-playbook -e @secrets.yml playbooks/lightrail.yml

# without acme-tls (ie., new host before dns)
ansible-playbook -e @secrets.yml --skip-tags certs playbooks/lightrail.yml
```

the service expects the database to already exist. fjall dbs can be copied offline (lightrail stopped). creating an empty dir (`mkdir /home/lightrail/data`) probably works for fresh backfill. then, `systemctl start lightrail`.


## gateway

public reverse proxy to home hosts over tailnet. tls, rate limiting, smol cache.
gateways run on different providers for whole-provider-outage redundancy, dns
load-balanced.

- sites/upstreams: [`inventory/group_vars/gateway.yml`](./inventory/group_vars/gateway.yml)
- per-site nginx: [`roles/gateway/templates/sites/`](./roles/gateway/templates/sites/)
- playbook: [`playbooks/gateway.yml`](./playbooks/gateway.yml)

```bash
ansible-playbook -e @secrets.yml playbooks/gateway.yml

# on a new host before committing to a letsencrypt rate-limited request
ansible-playbook -e @secrets.yml --skip-tags certs playbooks/gateway.yml
```

currently gateways each get their own certs with certbot, but we manage nginx
tls config manually. unexpected validation requests are forwarded to the other
gateway hosts.


## constellation

backlink index. [constellation source](https://tangled.org/microcosm.blue/microcosm-rs).

no public access, requests are proxied through gateways (see above) over the tailnet.

- main config: [`inventory/group_vars/constellation.yml`](./inventory/group_vars/constellation.yml)
- per-host config in [`inventory/host_vars/`](./inventory/host_vars/)
- playbook: [`playbooks/constellation.yml`](./playbooks/constellation.yml)

first-run setup needs the db restored from the public backup:

```bash
# log in as `constellation` user
cd ~
# proably run this in tmux, it takes a while:
./microcosm-rs/target/release/rocks-restore-from-backup ./data-download
# should complete with "backup restored."
mv ./data-download ./data

# and then as a user who can systemctl,
systemctl start constellation
```


## ssh

to rotate keys without fully rerunning all playbooks,

```bash
ansible-playbook -e @secrets.yml --tags ssh playbooks/site.yml
ansible-playbook -e @secrets.yml --tags ssh -K playbooks/monitor.yml

# dry run edition:
ansible-playbook -e @secrets.yml --tags ssh playbooks/site.yml --check --diff
```
