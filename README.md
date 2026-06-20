# Patroni PostgreSQL Cluster

Ansible playbooks untuk men-deploy PostgreSQL cluster dengan Patroni (HA).

## Struktur Project

```
├── ansible/
│   ├── common.yml              # Common role setup
│   ├── webapps.yml             # Web application server setup
│   ├── db-mysql.yml            # MySQL database provisioning
│   ├── postgresql-cluster.yml  # PostgreSQL + Patroni cluster
│   └── roles/
│       ├── batutah.postgresql/  # PostgreSQL role
│       ├── ha-postgresql/       # HA with Patroni + etcd
│       ├── haproxy/             # Load balancer
│       ├── webserver/           # Nginx + PHP-FPM
│       └── common/              # Base configuration
├── Vagrantfile                 # VM definition (4 nodes)
└── ansible.cfg
```

## Arsitektur

Cluster terdiri dari 4 node:

| Node      | IP               | Peran                          |
|-----------|------------------|---------------------------------|
| webapps   | 192.168.100.2    | Web server (Nginx, PHP-FPM)     |
| database1 | 192.168.100.3    | PostgreSQL primary + Patroni    |
| database2 | 192.168.100.4    | PostgreSQL standby + Patroni    |
| database3 | 192.168.100.5    | PostgreSQL standby + Patroni    |

## Quick Start

### Vagrant
```bash
vagrant up        # Boot semua VM
vagrant provision # Re-run Ansible playbooks
vagrant destroy   # Hapus semua VM
```

### Ansible Manual
```bash
# Setup database cluster (Patroni)
ansible-playbook ansible/postgresql-cluster.yml -i ansible/hosts.ini --become

# Setup MySQL
ansible-playbook ansible/db-mysql.yml -i ansible/hosts.ini --become

# Setup web server
ansible-playbook ansible/webapps.yml -i ansible/hosts.ini --become
```

## Variables (Hardcoded → Template)

Semua password sudah diubah menjadi Jinja2 template. Set nilai di inventory atau vars:

| Variable               | Description             | Default Value    |
|------------------------|-------------------------|------------------|
| `mysql_root_password`  | Root password MySQL     | —                |
| `mysql_user_password`  | User password MySQL     | —                |
| `patroni_admin_password`   | Patroni admin password    | —                |
| `patroni_replication_pass` | Replication user pass   | —                |
| `patroni_superuser_pass`   | Superuser password      | —                |

## Security Notes

- Semua password sekarang menggunakan Jinja2 template, **tidak ada password hardcoded** di repository.
- `.vagrant/` dan `klinik/*` sudah di-ignore.
- Jangan commit file `.env`, `*.pem`, atau secret lainnya.
