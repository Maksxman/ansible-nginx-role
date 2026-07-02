# Ansible nginx role

An Ansible role that installs and configures nginx, deploys a
templated homepage (Jinja2), and restarts via a handler on change.

## Structure
- `site.yml` — entry playbook
- `roles/nginx/` — the role (tasks, handlers, templates, defaults)

## Run
