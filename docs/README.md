# NetBox Ansible Integration - English Documentation

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Usage](#usage)
5. [Playbooks](#playbooks)
6. [Roles](#roles)
7. [Advanced Features](#advanced-features)
8. [Troubleshooting](#troubleshooting)
9. [Contributing](#contributing)

## Overview

This Ansible collection provides comprehensive integration with NetBox, enabling automated infrastructure management, inventory synchronization, and network documentation.

### Key Features

- **Bi-directional synchronization** between Ansible inventory and NetBox
- **Automated discovery** of network devices and servers
- **IP address management** with automatic allocation
- **Vulnerability scanning** and security assessment
- **Multi-language support** (English, French, German)
- **Extensible architecture** with custom roles and modules

## Installation

### Prerequisites

- Ansible 2.9 or higher
- Python 3.8 or higher
- NetBox 3.0 or higher
- Administrative access to target systems

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/pbonny/netbox-ansible.git
   cd netbox-ansible
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure NetBox connection**
   ```bash
   cp config/netbox.yml.example config/netbox.yml
   # Edit config/netbox.yml with your NetBox credentials
   ```

4. **Test the connection**
   ```bash
   ansible-playbook playbooks/test_connection.yml
   ```

## Configuration

### NetBox Configuration

Edit `config/netbox.yml`:

```yaml
netbox_url: "https://your-netbox-instance.com"
netbox_token: "your-api-token"
netbox_ssl_verify: true
default_site: "Main Office"
default_tenant: "IT Department"
```

### Ansible Configuration

The `ansible.cfg` file contains optimized settings for NetBox integration:

- Fact caching enabled for performance
- Connection persistence for faster execution
- Custom callback plugins for better logging

### Inventory Configuration

Configure your infrastructure in `inventory/hosts`:

```ini
[webservers]
web01.example.com ansible_host=192.168.1.10 site=Main role=WebServer
web02.example.com ansible_host=192.168.1.11 site=Main role=WebServer

[databases]
db01.example.com ansible_host=192.168.1.20 site=Main role=Database
```

## Usage

### Basic Operations

1. **Initialize entire infrastructure to NetBox**
   ```bash
   ansible-playbook playbooks/init_infrastructure.yml
   ```

2. **Add a single host**
   ```bash
   ansible-playbook playbooks/add_host.yml -e "hostname=new-server" -e "host_ip=192.168.1.100"
   ```

3. **Sync inventory from NetBox**
   ```bash
   ansible-playbook playbooks/sync_from_netbox.yml
   ```

4. **Run vulnerability assessment**
   ```bash
   ansible-playbook playbooks/vulnerability_scan.yml
   ```

### Advanced Usage

#### Custom Device Types

Define custom device types in group variables:

```yaml
# inventory/group_vars/all.yml
device_type_mapping:
  load_balancer: "Load Balancer"
  firewall: "Firewall"
  storage: "Storage Array"
```

#### Custom Fields

Add custom fields to NetBox devices:

```yaml
# inventory/host_vars/hostname.yml
device_custom_fields:
  warranty_expiry: "2025-12-31"
  support_contract: "Premium"
  environment: "Production"
```

## Playbooks

### Available Playbooks

| Playbook | Purpose | Variables |
|----------|---------|-----------|
| `init_infrastructure.yml` | Initialize all hosts to NetBox | None |
| `add_host.yml` | Add single host to NetBox | `hostname`, `host_ip`, `host_role` |
| `sync_from_netbox.yml` | Sync inventory from NetBox | None |
| `vulnerability_scan.yml` | Security vulnerability assessment | `scan_types` |
| `network_discovery.yml` | Network topology discovery | `scan_range` |
| `ip_management.yml` | IP address management | `network_cidr` |

### Running Playbooks

```bash
# With custom variables
ansible-playbook playbooks/add_host.yml \
  -e "hostname=web03" \
  -e "host_ip=192.168.1.12" \
  -e "host_role=WebServer"

# Limit to specific hosts
ansible-playbook playbooks/vulnerability_scan.yml --limit webservers

# Dry run
ansible-playbook playbooks/init_infrastructure.yml --check
```

## Roles

### netbox_inventory

Handles device creation and management in NetBox.

**Tasks:**
- Create/update devices
- Configure network interfaces
- Assign IP addresses

**Variables:**
```yaml
netbox_default_device_role: "Server"
netbox_default_site: "Main Office"
device_type_mapping:
  ubuntu: "Server"
  cisco: "Network Switch"
```

### system_info

Collects comprehensive system information.

**Tasks:**
- Hardware inventory
- Software packages
- Network configuration
- Running services

**Collected Data:**
- CPU, memory, disk information
- OS version and architecture
- Network interfaces and IP addresses
- Installed packages and services

### netbox_management

Advanced NetBox management features.

**Tasks:**
- IP address management
- Network and VLAN creation
- Custom field updates
- Device relationships

### vulnerability_scan

Security assessment and vulnerability detection.

**Tasks:**
- Port scanning
- Package vulnerability checks
- Security update detection
- Report generation

## Advanced Features

### Dynamic Inventory

Generate inventory directly from NetBox:

```bash
ansible-playbook playbooks/sync_from_netbox.yml
ansible-inventory -i inventory/generated_from_netbox.yml --list
```

### Custom Modules

The collection includes custom Ansible modules for NetBox:

- `netbox_device_info`
- `netbox_ip_available`
- `netbox_vlan_group`

### Event-Driven Automation

Integrate with NetBox webhooks for automated responses:

```yaml
# webhook_handler.yml
- name: Handle NetBox webhook
  hosts: localhost
  tasks:
    - name: Process device creation event
      debug:
        msg: "Device {{ webhook.data.name }} created"
```

## Troubleshooting

### Common Issues

1. **Connection timeouts**
   - Check NetBox URL and token
   - Verify SSL certificate settings
   - Increase timeout values in ansible.cfg

2. **Permission denied**
   - Ensure Ansible user has sudo access
   - Check SSH key permissions
   - Verify NetBox API token permissions

3. **Module not found**
   - Install required Python packages
   - Check Ansible version compatibility
   - Verify role paths in ansible.cfg

### Debug Mode

Enable verbose logging:

```bash
ansible-playbook playbook.yml -vvv
```

### Log Files

Check log files for detailed information:

- `logs/ansible.log` - Ansible execution logs
- `logs/netbox-ansible.log` - NetBox integration logs
- `reports/` - Generated reports and assessments

## Contributing

We welcome contributions! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Lint code
flake8 roles/ playbooks/
black roles/ playbooks/
```

### Coding Standards

- Follow PEP 8 for Python code
- Use YAML best practices
- Add documentation for new features
- Include examples in README files

---

*For more information, visit the [project repository](https://github.com/pbonny/netbox-ansible)*