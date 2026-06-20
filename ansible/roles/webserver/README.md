Pigimaru Setup Server
=========

Role that is used to setup a new server instance in the Pigimaru project.

Requirements
------------

Ansible 2.9
Ubuntu 20

Role Variables
--------------

```yml
# PHP Vars required
php_packages: []
php_user_pool_user: pigimaru
php_fpm_pm_max_children: 100
php_fpm_pm_start_servers: 5
php_fpm_pm_min_spare_servers: 1
php_fpm_pm_max_spare_servers: 5
php_fpm_pm_max_requests: 500

php_upload_max_filesize: 512M # default 512M
php_post_max_size: 512M # default 512M
php_memory_limit: 256M
php_expose_php: Off

# NGINX Vars
nginx_remove_default_vhost: yes # Bool
nginx_default_vhost_path: /etc/nginx/sites-enabled/default
nginx_vhost_path: /etc/nginx/conf.d
setup_vhost: yes
# Nginx vhosts vars
nginx_vhost:
  - server_name: whmcs.local
    doc_root: /vagrant/whmcs
    filename: whmcs.local.conf
    is_default_server: yes

# PostgreSQL Vars | depends geerlingguy.postgresql role | optional
postgresql_global_config_options:
  - option: unix_socket_directories
    value: '{{ postgresql_unix_socket_directories | join(",") }}' 
  - option: listen_addresses
    value: '*'
postgresql_databases:
  - name: ''
postgresql_users:
  - name: ''
    password: ''
```

Dependencies
------------

__Roles:__

- [geerlingguy.postgresql](https://github.com/geerlingguy/ansible-role-postgresql.git)
- [geerlingguy.rabbitmq](https://github.com/geerlingguy/ansible-role-rabbitmq.git)
- [geerlingguy.redis](https://github.com/geerlingguy/ansible-role-redis.git)

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

```yml
  - hosts: servers
    roles:
        - { role: pigimaru.setupserver }
```

License
-------

BSD

Author Information
------------------

&copy; 2021 - [Andi Susanto](https://jurnal.batutah.id)