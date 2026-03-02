# sysmgmt.debian

Ansible Collection für Ubuntu/Debian Systeme mit Fokus auf:

- sichere Systemaktualisierung (`apt update`, `apt upgrade -y`)
- Konfiguration von `rsyslog` und `logrotate`
- optionale Weiterleitung externer Logs an Graylog (GELF via `rsyslog`)

## Rollen

- `sysmgmt.debian.system_update`
- `sysmgmt.debian.logging`
- `sysmgmt.debian.external_logging`

## Playbooks

- `playbooks/full_system_management.yml`
- `playbooks/update_only.yml`
- `playbooks/logging_only.yml`

## Beispiel

```bash
ansible-playbook -i inventory.ini playbooks/full_system_management.yml
```
