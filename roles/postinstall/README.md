# Postinstall role

Role for the base setup of a new host.

This role covers:

- Upgrading the system and installing basic packages.
- Setting the hostname.
- Creating a service account for agents, with passwordless `sudo`.

## Requirements

`sudo` must be installed and the connecting user must be a sudoer.

## Tags

- `setup`: Upgrade the system, install packages and set the hostname.

## Role Variables

- `base_packages`: Packages to install.
- `hostname` (Optional): Hostname to set.

For other optional variables, check [`defaults/main.yml`](./defaults/main.yml).

## Service account

The password is locked, so `su` and password logins never work. Add a key to
the account's `~/.ssh/authorized_keys` by hand. `sudo` needs no password.

## Dependencies

No dependencies from other roles.

## Example Playbook

```yaml
- hosts: all
  become: true
  roles:
    - postinstall
```
