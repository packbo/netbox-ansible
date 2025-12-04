# NetBox Ansible Integration

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=for-the-badge&logo=ansible)](https://www.ansible.com/)
[![NetBox](https://img.shields.io/badge/netbox-%232055AE.svg?style=for-the-badge&logo=netbox)](https://netbox.dev/)

A comprehensive Ansible repository for seamless integration with NetBox, enabling complete infrastructure management and automation.

## Features / Fonctionnalités / Merkmale

### 🚀 Core Features / Fonctionnalités Principales / Hauptfunktionen

- **Complete Infrastructure Discovery**: Automatically discover and inventory all network devices and servers
- **NetBox Synchronization**: Bidirectional sync between Ansible inventory and NetBox
- **IP Address Management**: Automated IP allocation and free IP discovery
- **Network and VLAN Management**: Create and manage networks, VLANs, and subnets
- **System Information Gathering**: Collect OS versions, hardware details, and system specifications
- **Vulnerability Assessment**: Integrated security scanning and vulnerability detection
- **Multi-language Support**: English, French, and German documentation

### 📋 Detailed Functionality / Fonctionnalités Détaillées / Detaillierte Funktionalität

#### Inventory Management / Gestion de l'Inventaire / Inventarverwaltung
- Initialize entire IT infrastructure from inventory to NetBox
- Add new machines to inventory and automatically sync to NetBox
- Dynamic inventory generation from NetBox
- Host variable management and templating

#### Network Management / Gestion Réseau / Netzwerkverwaltung
- Check for available IP addresses in networks
- Network and subnet creation/deletion
- VLAN management and assignment
- Interface configuration and tracking

#### System Monitoring / Surveillance Système / Systemüberwachung
- Operating system version detection
- Hardware inventory collection
- Service and port monitoring
- Performance metrics gathering

#### Security / Sécurité / Sicherheit
- Vulnerability scanning integration
- Security assessment reporting
- Patch management tracking
- Compliance checking

## Quick Start / Démarrage Rapide / Schnellstart

### Prerequisites / Prérequis / Voraussetzungen

- Ansible 2.9+
- Python 3.8+
- NetBox 3.0+
- pynetbox Python library
- Administrative access to target systems

### Installation / Installation / Installation

```bash
# Clone the repository
git clone https://github.com/pbonny/netbox-ansible.git
cd netbox-ansible

# Install dependencies
pip install -r requirements.txt

# Configure NetBox connection
cp config/netbox.yml.example config/netbox.yml
# Edit config/netbox.yml with your NetBox credentials
```

### Basic Usage / Utilisation de Base / Grundlegende Nutzung

```bash
# Initialize entire infrastructure to NetBox
ansible-playbook playbooks/init_infrastructure.yml

# Add single host to NetBox
ansible-playbook playbooks/add_host.yml -e "hostname=new-server"

# Sync inventory from NetBox
ansible-playbook playbooks/sync_from_netbox.yml

# Run vulnerability assessment
ansible-playbook playbooks/vulnerability_scan.yml
```

## Documentation

- [English Documentation](docs/README.md)
- [Documentation Française](docs/README_fr.md)
- [Deutsche Dokumentation](docs/README_de.md)

## Configuration / Configuration / Konfiguration

### NetBox Configuration

Edit `config/netbox.yml`:

```yaml
netbox_url: "https://your-netbox-instance.com"
netbox_token: "your-api-token"
netbox_ssl_verify: true
default_site: "Main Office"
default_tenant: "IT Department"
```

### Inventory Configuration

Configure your inventory in `inventory/hosts` or use dynamic inventory from NetBox.

## Contributing / Contribution / Mitwirken

Contributions are welcome! Please feel free to submit a Pull Request.

## License / Licence / Lizenz

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author / Auteur / Autor

**Pascal Bonny** - pbonny - pbonny28@gmail.com

---

*Developed with love for DevOps engineers*

*P.S: Lint and spelling check helped by AI*