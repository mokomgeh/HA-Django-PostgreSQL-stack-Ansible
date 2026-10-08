# HA-Django-PostgreSQL-stack-Ansible
This is a 4-node, highly available web stack built and automated with Ansible on RockyLinux 9. It's a hands-on project (my first after my RHCE certification) applying my RHCSA / RHCE material to a real world multi-tier architecture.
The nodes are:
- 1 Load balancer (HAProxy)
- 2 Webservers (Django application + Nginx and Gunicorn)
- 1 PostgreSQL database

# Why I am building this project
I want to prove to myself that I can apply the skills I learned while studying for my certification to build a real-life working project. I also want some technical visibility to companies and hiring managers  

# What this project demonstrates
- Multi tier infrastructure automation with resuable Ansible roles (database, webserver, haproxy, selinux_firewalld)
- Load balancing with active HTTP health checks that fail a node when it cannot be reached
- Running a real-world application stack with SELinux enforcing, using booleans and file contexts instead of disabling it
- Host firewalls with firewalld, including source-restricted rich rules for the database port
- Secrets management with ansible-vault
- Idempotent provisioning: safe to re-run at any time
- Serving Django in production style: Nginx -> Gunicorn (systemd unit) -> django, with static  files collected and migrations run once per deploy

# Project Architecture
<img width="252" height="422" alt="Project structure" src="https://github.com/user-attachments/assets/8c63d22b-18d1-4235-bdcf-b6ab54d16244" />

# Stack
1. OS                    -      RockyLinux 9 
2. Provisioning          -      Ansible (Automation)
3. Load Balancer         -      HAProxy (Web traffic distribution)
4. App Server            -      Django (Web app backend)
5. Web Server            -      Nginx (Reverse proxy)
6. Database              -      PostgreSQL 16 (Database Storage)
7. Security              -      SELinux & Firewalld (Mandatory Access control)

# Project Tasks
1. VM provisioning and ansible base configuration (ansible.cfg file, inventories and ssh connection)
2. ansible node general configurations
3. database node configuration (Posgresql installation and configuration.)
4. webserver nodes configuration (django and nginx setup and configuration)
5. load balancer configuration (configure HAProxy)
6. Code optimization
7. Bug fixes

# Design Decisions
- SELinux enforcing, not disabled. Instead of turning SELinux off to make the project work easily, each node gets exactly the permissions it needs
    . haproxy_connect_any lets HAProxy reach it's backends
    . httpd_can_network_connect and httpd_can network_connect_db let Nginx proxy to Gunicorn and the app  reach PostgreSQL
    . Custom file contexts (httpd_sys_content_t, httpd_log_t) let Nginx serve the app's static files and write logs outside the default paths
 
- Database locked down in two layers
    . pg_hba.conf only accepts the app's user (django), from the web nodes' IPs, using the scram-sha-256
    . a firewalld rich rule only opens 5432 to those same IPs

- Database port is open only to webserver IPs only

- Load Balancer Health Checks that don't just check if a port is open but rather whether the application can actually reach the database

- Load Balancer stats page is bound to localhost and accessed through an SSH tunnel, so there's no admin surface on the network

- The webserver nodes are only accessible through the load balancer's IP with a firewalld rich rule

- Secrets never in plain text. The database password, Django secret key and HAProxy stats password live in an Ansible vault file. They're rendered onto the web nodes as a 0600 .env file which is owned by the app user and tasks that touch them use no_log

- Safe to rerun
    . initdb only runs if the cluster doesn't exist
    . The virtualenv is only created once
    . HAProxy config is validated (haproxy -c) before it's installed
    . Database migrations run on a single node (run_once) to avoid race conditions


# How to run the Project
## Prerequisites
- A linux host with KVM/libvirt (built and tested on Fedora)
- Vagrant with vagrant-libvirt plugin
- Ansible
- About 4GB of free RAM on host machine (4VMs x 1 GB)

## 1 .Clone the repo and boot the VMs
git clone https://github.com/mokomgeh/HA-Django-PostgreSQL-stack-Ansible.git
cd HA-Django-PostgreSQL-stack-Ansible
vagrant up

## 2. Install the required Ansible collections
ansible-galaxy collection install -r collections/requirements.yml   

## 3. Create your own secrets.
The commited vault.yml (in inventory/group_vars/all/vault.yml) is encrypted with my password, so replace it with your own
echo 'your-vault-password' > .vault_pass && chmod 600 .vault_pass
rm inventory/group_vars/all/vault.yml
ansible-vault create inventory/group_vars/all/vault.yml

Add these keys to the vault file

vault_postgresql_password: "change-me"
vault_django_secret_key: "a-long-random-string"
vault_haproxy_stats_password: "change-me"

## 4. Run the playbook
ansible-playbook playbooks/main.yml

# Verify it works
The app: open http://192.168.56.4/ and refresh a few times. The "server by" hostname alternates between web1 and web2

For the HAProxy stats, because it is bound to our localhost and accessed through SSH tunnel, from the host machine, run "vagrant ssh lb -- -L 8404:127.0.0.1:8404", the open http://localhost:8404/stats

Idempotency test: Run the playbook a second time and you'll notice the recap shows little or no changed.

# Failover Tests
| Test | How | Expected result |
|------------------|------------------------------------------------------|-----------------|
| App process dies | `vagrant ssh web1 -c "sudo systemctl stop gunicorn"` | web1 turns red on the stats page within ~15 s; all traffic goes to web2 with no errors |
| Whole node dies | `vagrant halt web2` | Same as above for web2 |
| Recovery | `vagrant up web2` or restart gunicorn | Node passes 2 health checks and rejoins the pool |
| Database down | `vagrant ssh db -c "sudo systemctl stop postgresql-16"` | Both web nodes fail health checks and HAProxy returns 503. This is expected, because the database is a single point of failure (see below) |

# Known limitations

This is a lab project, and these are deliberate scope limits I plan to address:

- **The load balancer and database are single points of failure.** High availability currently covers the application tier only.
- **HTTP only.** There is no TLS yet.
- **No automated tests or CI yet.**
- **No backups or monitoring yet.**

# What I learned

Building this project I learned several things:

- I got an insight in how ansible is used in a real-world application. I tried to use as many ansible concepts as possible to thoroughly understand and see it's implementation
- I learned how to setup, configure (postgresql.conf) and secure (in pg_hba.conf) a database for a production application and not just for local use
- How to deploy a django application for real world use using nginx and gunicorn
- I learned SELinux labelling and boolean and applied those in the application. This was a huge learning curve for me as I found SELinux challenging. I had initially disabled SELinux for easy testing of the app as I developped it but it wouldn't be a useful production type application if security was disabled so I decided to implement it. This was the most challenging aspect of this project. Below are some of the major SELinux hurdles I ran into, when trying to test and debug to make the project run:
    a. I noticed my webserver nodes specifically kept failing. During debugging, I noticed Nginx couldn't start. The task to Enable and start Nginx kept failing. Logging into a webserver node and running "**sudo journalctl -xeu nginx.service**", I could see the error " **web1 nginx[57689]: nginx: [emerg] open() "/opt/django/myproject/logs/nginx-access.log" failed (13: Permission denied) **". This was because, I had configured it to use custom directories and that directory (/opt/django/myproject/logs) is not labelled with httpd_log_t which enables the webserver to write logs to it. I fixed that by labelling the directories with httpd_log_t (in the webserver roles/tasks/main.yml)
    b. After fixing the above issue, I also noticed Nginx starts however this time, every request returned a 502 Bad Gateway, Health checks failed. Logging into a webserver node and running "**curl -i http://localhost/server/ (Nginx answers, but with: HTTP/1.1 502 Bad Gateway)** ", testing gunicorn (curl -s http://127.0.0.1:8000/server/) on the otherhand printed the webserver name indicating gunicorn is fine HAProxy marked both webserver nodes down and the app displayed a **503 Service Unavailable error** . I realized this was because nginx couldn't proxy or bind to port 8000 (Gunicorn's default port) because it wasn't explicitly labelled as a web port (8000 is not among the default ports labelled with httpd_port_t). I initially fixed this by allowing nginx to make network connections by setting the boolean "httpd_can_network_connect" to true (which worked) but I later refined it to allowing just the django project's app port to be labelled with httpd_port_t (selinux_firewalld role/tasks/main.yml) to make the setup more secure, then I set httpd_can_network_relay boolean to on so SELinuxs can allow Nginx to act as the reverse proxy. This fixed the issue
    c. The other major issue I noticed after fixing the 2 above was my project still wouldn't start. logging into my webserver nodes, gunicorn and nginx were working fine. However, logging into the loadbalancer node, I noticed HAProxy was active and running but I was getting " **cannot bind socket (Permission denied) for [127.0.0.1:8404]**" error. SELinux was denying HAProxy permission to bind to port 8404 (stats port). When one listener fails, HAProxy refuses to run the whole config. Error "Some protocols failed to start their listeners!. Exiting". Similar to the above solution, I initially fixed this by setting the boolean "haproxy_connect_any" to true but later refined it (as a security reason) to labelling only the stats port (8404) with http_port_t (selinux_firewalld role/tasks/main.yml). 
    d. While troubleshooting "c", I noticed because of the order in which I wrote my tasks, my role starts HAProxy before deploying my config, and as a result, it first ran with the package's default config. When the reload with my config failed, HAProxy kept running the old one, so systemd reported it as healthy while nothing listened on port 80. As a fix, I reordered the role to deploy the config before starting the service, so it never runs on the default config.


# What I will do differently if I had to start over

The biggest adjustment I will make will be designing and building this project with security as the fundamental pillar rather than thinking of it as an add-on
