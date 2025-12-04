# Intégration NetBox Ansible - Documentation Française

## Table des Matières

1. [Vue d'Ensemble](#vue-densemble)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Utilisation](#utilisation)
5. [Playbooks](#playbooks)
6. [Rôles](#rôles)
7. [Fonctionnalités Avancées](#fonctionnalités-avancées)
8. [Dépannage](#dépannage)
9. [Contribution](#contribution)

## Vue d'Ensemble

Cette collection Ansible fournit une intégration complète avec NetBox, permettant la gestion automatisée de l'infrastructure, la synchronisation de l'inventaire et la documentation réseau.

### Fonctionnalités Clés

- **Synchronisation bidirectionnelle** entre l'inventaire Ansible et NetBox
- **Découverte automatisée** des équipements réseau et serveurs
- **Gestion des adresses IP** avec allocation automatique
- **Analyse de vulnérabilités** et évaluation de sécurité
- **Support multilingue** (Anglais, Français, Allemand)
- **Architecture extensible** avec rôles et modules personnalisés

## Installation

### Prérequis

- Ansible 2.9 ou supérieur
- Python 3.8 ou supérieur
- NetBox 3.0 ou supérieur
- Accès administratif aux systèmes cibles

### Étapes d'Installation

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/pbonny/netbox-ansible.git
   cd netbox-ansible
   ```

2. **Installer les dépendances Python**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configurer la connexion NetBox**
   ```bash
   cp config/netbox.yml.example config/netbox.yml
   # Éditer config/netbox.yml avec vos identifiants NetBox
   ```

4. **Tester la connexion**
   ```bash
   ansible-playbook playbooks/test_connection.yml
   ```

## Configuration

### Configuration NetBox

Éditez `config/netbox.yml` :

```yaml
netbox_url: "https://votre-instance-netbox.com"
netbox_token: "votre-jeton-api"
netbox_ssl_verify: true
default_site: "Bureau Principal"
default_tenant: "Département IT"
```

### Configuration Ansible

Le fichier `ansible.cfg` contient des paramètres optimisés pour l'intégration NetBox :

- Cache des faits activé pour les performances
- Persistance de connexion pour une exécution plus rapide
- Plugins de callback personnalisés pour un meilleur logging

### Configuration de l'Inventaire

Configurez votre infrastructure dans `inventory/hosts` :

```ini
[serveurs_web]
web01.example.com ansible_host=192.168.1.10 site=Principal role=ServeurWeb
web02.example.com ansible_host=192.168.1.11 site=Principal role=ServeurWeb

[bases_donnees]
db01.example.com ansible_host=192.168.1.20 site=Principal role=BaseDeDonnees
```

## Utilisation

### Opérations de Base

1. **Initialiser toute l'infrastructure vers NetBox**
   ```bash
   ansible-playbook playbooks/init_infrastructure.yml
   ```

2. **Ajouter un seul hôte**
   ```bash
   ansible-playbook playbooks/add_host.yml -e "hostname=nouveau-serveur" -e "host_ip=192.168.1.100"
   ```

3. **Synchroniser l'inventaire depuis NetBox**
   ```bash
   ansible-playbook playbooks/sync_from_netbox.yml
   ```

4. **Lancer l'évaluation des vulnérabilités**
   ```bash
   ansible-playbook playbooks/vulnerability_scan.yml
   ```

### Utilisation Avancée

#### Types d'Équipement Personnalisés

Définissez des types d'équipement personnalisés dans les variables de groupe :

```yaml
# inventory/group_vars/all.yml
device_type_mapping:
  load_balancer: "Répartiteur de Charge"
  firewall: "Pare-feu"
  storage: "Baie de Stockage"
```

#### Champs Personnalisés

Ajoutez des champs personnalisés aux équipements NetBox :

```yaml
# inventory/host_vars/nom_hote.yml
device_custom_fields:
  warranty_expiry: "2025-12-31"
  support_contract: "Premium"
  environment: "Production"
```

## Playbooks

### Playbooks Disponibles

| Playbook | Objectif | Variables |
|----------|----------|-----------|
| `init_infrastructure.yml` | Initialiser tous les hôtes vers NetBox | Aucune |
| `add_host.yml` | Ajouter un seul hôte à NetBox | `hostname`, `host_ip`, `host_role` |
| `sync_from_netbox.yml` | Synchroniser l'inventaire depuis NetBox | Aucune |
| `vulnerability_scan.yml` | Évaluation des vulnérabilités de sécurité | `scan_types` |
| `network_discovery.yml` | Découverte de la topologie réseau | `scan_range` |
| `ip_management.yml` | Gestion des adresses IP | `network_cidr` |

### Exécution des Playbooks

```bash
# Avec variables personnalisées
ansible-playbook playbooks/add_host.yml \
  -e "hostname=web03" \
  -e "host_ip=192.168.1.12" \
  -e "host_role=ServeurWeb"

# Limiter à des hôtes spécifiques
ansible-playbook playbooks/vulnerability_scan.yml --limit serveurs_web

# Exécution à blanc
ansible-playbook playbooks/init_infrastructure.yml --check
```

## Rôles

### netbox_inventory

Gère la création et la gestion des équipements dans NetBox.

**Tâches :**
- Créer/mettre à jour les équipements
- Configurer les interfaces réseau
- Attribuer les adresses IP

**Variables :**
```yaml
netbox_default_device_role: "Serveur"
netbox_default_site: "Bureau Principal"
device_type_mapping:
  ubuntu: "Serveur"
  cisco: "Commutateur Réseau"
```

### system_info

Collecte des informations système complètes.

**Tâches :**
- Inventaire matériel
- Packages logiciels
- Configuration réseau
- Services en cours d'exécution

**Données Collectées :**
- CPU, mémoire, informations disque
- Version OS et architecture
- Interfaces réseau et adresses IP
- Packages installés et services

### netbox_management

Fonctionnalités avancées de gestion NetBox.

**Tâches :**
- Gestion des adresses IP
- Création de réseaux et VLAN
- Mises à jour de champs personnalisés
- Relations entre équipements

### vulnerability_scan

Évaluation de sécurité et détection de vulnérabilités.

**Tâches :**
- Analyse de ports
- Vérification des vulnérabilités de packages
- Détection des mises à jour de sécurité
- Génération de rapports

## Fonctionnalités Avancées

### Inventaire Dynamique

Générez l'inventaire directement depuis NetBox :

```bash
ansible-playbook playbooks/sync_from_netbox.yml
ansible-inventory -i inventory/generated_from_netbox.yml --list
```

### Modules Personnalisés

La collection inclut des modules Ansible personnalisés pour NetBox :

- `netbox_device_info`
- `netbox_ip_available`
- `netbox_vlan_group`

### Automatisation par Événements

Intégrez avec les webhooks NetBox pour des réponses automatisées :

```yaml
# webhook_handler.yml
- name: Gérer le webhook NetBox
  hosts: localhost
  tasks:
    - name: Traiter l'événement de création d'équipement
      debug:
        msg: "Équipement {{ webhook.data.name }} créé"
```

## Dépannage

### Problèmes Courants

1. **Délais de connexion dépassés**
   - Vérifiez l'URL et le jeton NetBox
   - Vérifiez les paramètres de certificat SSL
   - Augmentez les valeurs de délai dans ansible.cfg

2. **Permission refusée**
   - Assurez-vous que l'utilisateur Ansible a un accès sudo
   - Vérifiez les permissions des clés SSH
   - Vérifiez les permissions du jeton API NetBox

3. **Module non trouvé**
   - Installez les packages Python requis
   - Vérifiez la compatibilité de la version Ansible
   - Vérifiez les chemins des rôles dans ansible.cfg

### Mode Débogage

Activez le logging verbeux :

```bash
ansible-playbook playbook.yml -vvv
```

### Fichiers de Log

Vérifiez les fichiers de log pour des informations détaillées :

- `logs/ansible.log` - Logs d'exécution Ansible
- `logs/netbox-ansible.log` - Logs d'intégration NetBox
- `reports/` - Rapports et évaluations générés

## Contribution

Nous accueillons les contributions ! Veuillez suivre ces directives :

1. Fork le dépôt
2. Créer une branche de fonctionnalité
3. Apporter vos modifications
4. Ajouter des tests si applicable
5. Soumettre une pull request

### Configuration de Développement

```bash
# Installer les dépendances de développement
pip install -r requirements-dev.txt

# Lancer les tests
pytest tests/

# Linter le code
flake8 roles/ playbooks/
black roles/ playbooks/
```

### Normes de Codage

- Suivez PEP 8 pour le code Python
- Utilisez les meilleures pratiques YAML
- Ajoutez de la documentation pour les nouvelles fonctionnalités
- Incluez des exemples dans les fichiers README

---

*Pour plus d'informations, visitez le [dépôt du projet](https://github.com/pbonny/netbox-ansible)*