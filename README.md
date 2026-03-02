# System-Management-Ansible

Dieses Repository enthält eine komplette Ansible Collection für Ubuntu/Debian Systeme.

## Struktur

- `galaxy_collection/ansible_collections/sysmgmt/debian`
  - Rollen für Updates, lokales Logging und externe Logs (Graylog)
  - fertige Playbooks für Vollbetrieb oder Teilbereiche

## Schnellstart

```bash
cd galaxy_collection/ansible_collections/sysmgmt/debian
ansible-playbook -i inventory.ini playbooks/full_system_management.yml
```

## Wichtige Variablen

- `reboot_if_required`: Reboot nach Updates falls `/var/run/reboot-required` existiert
- `custom_logrotate_rules`: Liste zusätzlicher logrotate Regeln
- `external_logging_enabled`: Schaltet Graylog Weiterleitung ein/aus
- `graylog_host`, `graylog_port`, `graylog_protocol`: Zielsystem für externe Logs
