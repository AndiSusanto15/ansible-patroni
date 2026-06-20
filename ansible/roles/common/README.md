# Common packages pigimaru roles

## How to use

```bash
cd /ansible/project/dir
git clone git@scm.getih.net:ansible/common.git roles/common
```

Sample `playbook.yml` file:

```yml
---
- hosts: production
  roles:
    - {role: common}
```

Ansible command

```bash
ansible-playbook -i hosts.ini playbook.yml
```

&copy; 2021 | [Andi Susanto](https://jurnal.batutah.id)