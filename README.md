# Ansible Collection - opscores.postgresql

Enterprise-grade Ansible collection for PostgreSQL deployment and management

## Overview

This collection provides a comprehensive modular solution for installing, configuring, managing, and monitoring PostgreSQL in enterprise environments. Each role in the collection is responsible for a specific aspect of PostgreSQL management, ensuring flexibility, modularity, and scalability of the architecture. Roles are designed with idempotency, security-by-design, and enterprise deployment practices in mind.

## Architecture

For detailed architecture and usage instructions, see the main documentation file `PostgreRoleCollection.md` in the parent directory.

## Quick Start

### Install the collection

```bash
ansible-galaxy collection install opscores.postgresql
```

### Run deployment out-of-the-box

```bash
# Run a ready-made playbook with a built-in profile
ansible-playbook opscores.postgresql.deploy-standalone -i your_inventory.ini
```

## Features

- Modular architecture with specialized roles
- Support for PostgreSQL 16, 17, 18
- Enterprise-grade security and performance tuning
- Hybrid approach to variable management
- Self-contained profiles for different deployment types
- Integration with monitoring and backup systems

## License

This collection is licensed under the MIT License.
