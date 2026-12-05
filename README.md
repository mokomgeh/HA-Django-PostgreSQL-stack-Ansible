# HA-Django-PostgreSQL-stack-Ansible

This is a 4-node, web stack with a highly available application tier built and automated with Ansible on Rocky Linux 9. It's a hands-on project (my first after earning my RHCE certification) applying my RHCSA / RHCE material to a production-style multi-tier deployment.

The nodes are:

- 1 Load balancer (HAProxy)
- 2 Webservers (Django application + Nginx and Gunicorn)
- 1 PostgreSQL database

## What this project demonstrates

- Multi tier infrastructure automation with reusable Ansible roles (`common`, `selinux_firewalld`, `database`, `webserver`, `haproxy`)
- Load balancing with active HTTP health checks that fail a node when it cannot be reached
- Running a real-world application stack with SELinux enforcing, using "port labels", "file contexts" and "single boolean" instead of disabling it
- Host firewalls with firewalld, including source-restricted rich rules for the database port
- Secrets management with ansible-vault
- Idempotent provisioning: safe to re-run at any time
- Serving Django in production style: Nginx -> Gunicorn (systemd unit) -> django, with static files collected and migrations run once per deploy

## Architecture

![Architecture](pics/architecture.png)

![Architecture](pics/Index.png)

## Stack

| Layer | Technology |
|---|---|
| OS | Rocky Linux 9 |
| Provisioning | Ansible, Vagrant + libvirt |
| Load balancer | HAProxy |
| Web server | Nginx (reverse proxy) |
| App server | Gunicorn |
| Framework | Django |
| Database | PostgreSQL 16 |
| Security | SELinux (mandatory access control), firewalld (host firewall) |

## Repository layout

```text
.
├── Vagrantfile                  # the 4 VMs and their private IPs
├── ansible.cfg                  # inventory, vault password file, SSH settings
├── collections/requirements.yml # pinned Ansible collections
├── inventory/
│   ├── hosts.ini                # loadbalancer, webservers and database groups
│   └── group_vars/              # variables per group, plus the vault in all/
├── playbooks/main.yml           # runs every role in order
├── roles/
│   ├── common/                  # packages, updates, app user
│   ├── selinux_firewalld/       # SELinux enforcing, port labels, firewall rules
│   ├── database/                # PostgreSQL install, config, database and user
│   ├── webserver/               # Django app, Gunicorn, Nginx
│   └── haproxy/                 # load balancer and stats page
└── django_app/                  # the demo notes app
```

## Design Decisions

- **SELinux enforcing, not disabled.** Instead of turning SELinux off to make the project work, each node gets only the permissions it needs:
  - ports 8000 (Gunicorn) and 8404 (HAProxy stats) are labelled `http_port_t`
  - `httpd_can_network_relay` lets Nginx act as a reverse proxy
  - custom file contexts (`httpd_sys_content_t`, `httpd_log_t`) let Nginx serve the app's static files and write logs outside the default paths
- **Database locked down in two layers:**
  - `pg_hba.conf` only accepts the app's user, from the web nodes' IPs, using `scram-sha-256`
  - a firewalld rich rule only opens port 5432 to those same IPs
- **Health checks that test the whole path.** HAProxy doesn't just check that a port is open. It checks that the application can actually reach the database.
- **No admin surface on the network.** The HAProxy stats page is bound to localhost and reached through an SSH tunnel.
- **Web nodes reachable only through the load balancer.** A firewalld rich rule allows port 80 on the web nodes from the load balancer's IP only.
- **Secrets never in plain text.** The database password, Django secret key and HAProxy stats password live in an Ansible vault file. They are rendered onto the web nodes as a `0600` `.env` file owned by the app user, and tasks that handle them use `no_log`.
- **Safe to re-run:**
  - `initdb` only runs if the cluster doesn't exist
  - the virtualenv is only created once
  - the HAProxy config is validated (`haproxy -c`) before it is installed
  - database migrations run on a single node (`run_once`) to avoid race conditions

## How it works

Clients reach the stack only through HAProxy on the load balancer (`192.168.56.4:80`), which distributes requests round-robin across the two web nodes. Each web node runs Nginx on port 80, which proxies to Gunicorn on `127.0.0.1:8000`, which runs the Django app. Both web nodes use the same PostgreSQL 16 database on `db`, so data stays consistent whichever node serves a request.

HAProxy checks each backend with `GET /health/` every 5 seconds. That endpoint runs `SELECT 1` against the database, so it only passes when **the app can reach PostgreSQL, not just when the port is open**. A node is removed after 3 failed checks (about 15 seconds) and returns after 2 successful ones.

The inventory drives the configuration. The HAProxy backend list, the `pg_hba.conf` entries and the firewalld rule for port 5432 are all generated from the `webservers` inventory group, so nothing lists the web nodes by hand.

> **Note:** Submitting a note sends two requests: a POST and then a redirect (GET). Round-robin can send them to different nodes, so a note may show "created on web2" while the page says "handled by web1". This is expected and shows the load balancing at work.

### Adding a third web server

1. Add a VM to the `Vagrantfile`:
   ```ruby
   config.vm.define "web3" do |web3|
       web3.vm.hostname = "web3"
       web3.vm.network "private_network", ip: "192.168.56.8"
   end
   ```
2. Add it to the `[webservers]` group in `inventory/hosts`:
   ```ini
   web3 ansible_host=192.168.56.8
   ```
3. Boot it and run the playbook again:
   ```bash
   vagrant up web3
   ansible-playbook playbooks/main.yml
   ```

HAProxy, `pg_hba.conf` and the database firewall rule pick up web3 automatically. Check that it shows as UP on the stats page.


## How to run the Project

### Prerequisites

- A linux host with KVM/libvirt (built and tested on Fedora)
- Vagrant with vagrant-libvirt plugin
- Ansible
- About 4GB of free RAM on host machine (4VMs x 1 GB)

### 1 .Clone the repo and boot the VMs

```bash
git clone https://github.com/mokomgeh/HA-Django-PostgreSQL-stack-Ansible.git
cd HA-Django-PostgreSQL-stack-Ansible
vagrant up
```

### 2. Install the required Ansible collections

```bash
ansible-galaxy collection install -r collections/requirements.yml   
```

### 3. Create your own secrets.

The committed vault.yml (in inventory/group_vars/all/vault.yml) is encrypted with my password, so replace it with your own. `ansible.cfg` reads the vault password from `.vault_pass`, which is git-ignored.
Run the following commands:  

```bash
echo 'your-vault-password' > .vault_pass && chmod 600 .vault_pass
rm inventory/group_vars/all/vault.yml
ansible-vault create inventory/group_vars/all/vault.yml
```

Add these keys to the vault file
```yaml
vault_postgresql_password: "change-me"
vault_django_secret_key: "a-long-random-string"
vault_haproxy_stats_password: "change-me"
```

### 4. Run the playbook

`ansible-playbook playbooks/main.yml`

## Verify it works

**The app:** open http://192.168.56.4/ and refresh a few times. The "handled by" hostname alternates between web1 and web2

**HAProxy Stats:** only listens on localhost because it is bound to it, so open an SSH tunnel from your host:

```bash
vagrant ssh lb -- -L 8404:127.0.0.1:8404
```

Then open http://localhost:8404/stats.

**Idempotency test:** Run the playbook a second time and you'll notice the recap shows changed=0.

## Failover Tests

| Test | How | Expected result |
|------------------|------------------------------------------------------|-----------------|
| App process dies | `vagrant ssh web1 -c "sudo systemctl stop gunicorn"` | web1 turns red on the stats page within ~15 s; all traffic goes to web2 with no errors |
| Whole node dies | `vagrant halt web2` | Same as above for web2 |
| Recovery | `vagrant up web2` or restart gunicorn | Node passes 2 health checks and rejoins the pool |
| Database down | `vagrant ssh db -c "sudo systemctl stop postgresql-16"` | Both web nodes fail health checks and HAProxy returns 503. This is expected, because the database is a single point of failure (see below) |
| `missing required arguments: login_db` on a fresh install | `community.postgresql` 4.0 renamed a module parameter, and `requirements.yml` allowed any newer version | Switched to `login_db` and pinned the collection to `>=4.0.0,<5.0.0` ([details](#troubleshooting)) |
| `Depsolve Error` on some nodes during "Update system" | Rocky mirrors were partly synced, so BaseOS and AppStream had mismatched `python3` builds | Added `nobest: true` and retries to the update task ([details](#troubleshooting)) |


![Failover Tests](pics/gunicorn_stopped_node1.png)
`sudo systemctl stop gunicorn`

![Failover Tests](pics/database_down.png)
`vagrant ssh db -c "sudo systemctl stop postgresql-16"`

## What I learned

- **Ansible beyond the exam.** Structuring a multi-node deployment into reusable roles, deriving configuration from inventory (HAProxy backends, `pg_hba.conf` entries and firewall rules are all generated from the `webservers` group), and keeping every task idempotent.
- **Production-style PostgreSQL.** Tuning `postgresql.conf`, restricting access in `pg_hba.conf` with `scram-sha-256`, and backing that up with firewalld source rules.
- **Deploying Django properly.** Nginx → Gunicorn (systemd) → Django, with static files collected and migrations run once per deploy.
- **SELinux in enforcing mode.** The most challenging part of the project. I initially disabled SELinux to get the stack working, then re-enabled it and resolved each denial with the narrowest permission that worked, rather than broad booleans. I debugged layer by layer: `journalctl -xeu <service>` for startup failures and `curl` against each hop (HAProxy → Nginx → Gunicorn) to isolate where requests failed.

### Issues I hit and how I fixed them

| Symptom | Root cause | Fix |
|---|---|---|
| Nginx failed to start: `open() ".../logs/nginx-access.log" failed (13: Permission denied)` | Custom log directory was not labelled for web server writes | Labelled the logs directory `httpd_log_t` (webserver role) |
| Nginx returned `502 Bad Gateway`; HAProxy marked both backends down, while Gunicorn responded on `127.0.0.1:8000` | SELinux blocked Nginx from connecting to port 8000, which is not a web port in the default policy | First used `httpd_can_network_connect` (too broad). Final fix: label port 8000 as `http_port_t` and enable `httpd_can_network_relay` |
| HAProxy: `cannot bind socket (Permission denied) [127.0.0.1:8404]` followed by `Some protocols failed to start their listeners! Exiting` | SELinux did not allow HAProxy to bind the stats port | First used `haproxy_connect_any` (too broad). Final fix: label port 8404 as `http_port_t` |
| systemd reported HAProxy healthy, but nothing listened on port 80 | The role started HAProxy before deploying its config; when the reload failed, it kept running the package default | Reordered the role to deploy and validate the config (`haproxy -c`) before starting the service |

## Troubleshooting

### `missing required arguments: login_db` (database role)

**Cause:** `community.postgresql` 4.0.0 removed the old `database`/`db` parameter names from `postgresql_privs` and replaced them with `login_db`. `requirements.yml` allowed any version from 3.0.0 up, so a fresh install got 4.x and the old parameter name stopped working.

**Fix:** The role now uses `login_db`, and the collection is pinned to a known major version:

```yaml
- name: community.postgresql
  version: ">=4.0.0,<5.0.0"
```

The pin means a new major release can't change module parameters without warning. When a new major version comes out, read its changelog, update the role and raise the pin on purpose. To reinstall the pinned versions:

```bash
ansible-galaxy collection install -r collections/requirements.yml --force
```

### `Depsolve Error` during "Update system" on some nodes

**Cause:** Each VM gets its packages from a Rocky Linux mirror picked from a list, so different VMs can use different mirrors. Right after a package update is released, a mirror may have the new version in BaseOS but not in AppStream, or the other way round. Packages that must match exactly (such as `python3` and `python-unversioned-command`) then can't be resolved. Some nodes succeed and others fail even though they start from the same image.

**Fix:** The update task uses `nobest: true`, so dnf installs the newest set of packages that fit together instead of failing. It also retries with refreshed repo data:

```yaml
- name: Update system
  ansible.builtin.dnf:
    name: "*"
    state: latest
    update_cache: true
    nobest: true
  register: dnf_update
  retries: 3
  delay: 30
  until: dnf_update is succeeded
```

If it still fails, wait a few hours for the mirrors to catch up, or run `sudo dnf clean all` on the failing node and run the playbook again. Taking a snapshot after a good first run (`vagrant snapshot save clean`) avoids downloading every update again each time you rebuild.


## Known limitations

This is a lab project, and these are deliberate scope limits I plan to address:

- **The load balancer and database are single points of failure.** High availability currently covers the application tier only.
- **HTTP only.** There is no TLS yet.
- **No automated tests or CI yet.**
- **No backups or monitoring yet.**