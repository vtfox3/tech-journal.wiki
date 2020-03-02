```
---
  -name: webmin sys265
         hosts: webmin
         become: true
         vars:
             install_utilities: true
             firewalld_enable: true
         roles
         - semuadmin.webmin
```