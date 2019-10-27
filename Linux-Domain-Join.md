## Installing Realmd on web01 server:
* sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

## Joining the domain:
* realm join --user=james.fox-adm@james.local james.local
* enter correct password
* to check domain type _realm list_