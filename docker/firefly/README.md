# Firefly

Docker Compose project that sets up:
- **Firefly III**, a personal finance manager
- **firefly-importer**, a custom app for importing bank exports into it.

## Requirements

**Docker** is required to be installed. It can be installed using the `docker`
role.

## Tags

No tags exist for this project.

## Variables

- `version_tags`: Dictionary with the versions for each service.
- `firefly_url`: Full URL Firefly III is served from.
- `firefly_app_key`: Firefly III encryption key. Must stay the same for the
    life of the database.
- `firefly_static_cron_token`: Token used by the cron container to trigger
    Firefly III's daily jobs.

## Dependencies

The `docker` task must be run at least once before running the playbook.

## Example Playbook

```yaml
- hosts: all
  become: true
  vars:
    service: firefly
  tasks:
    - name: Deploy service
      ansible.builtin.import_role:
        name: docker
        tasks_from: deploy.yml
```
