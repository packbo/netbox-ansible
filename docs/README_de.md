# NetBox Ansible Integration - Deutsche Dokumentation

## Inhaltsverzeichnis

1. [Überblick](#überblick)
2. [Installation](#installation)
3. [Konfiguration](#konfiguration)
4. [Nutzung](#nutzung)
5. [Playbooks](#playbooks)
6. [Rollen](#rollen)
7. [Erweiterte Funktionen](#erweiterte-funktionen)
8. [Fehlerbehebung](#fehlerbehebung)
9. [Mitwirken](#mitwirken)

## Überblick

Diese Ansible-Sammlung bietet umfassende Integration mit NetBox und ermöglicht automatisierte Infrastrukturverwaltung, Inventarsynchronisation und Netzwerkdokumentation.

### Hauptfunktionen

- **Bidirektionale Synchronisation** zwischen Ansible-Inventar und NetBox
- **Automatisierte Erkennung** von Netzwerkgeräten und Servern
- **IP-Adressenverwaltung** mit automatischer Zuweisung
- **Schwachstellenscan** und Sicherheitsbewertung
- **Mehrsprachige Unterstützung** (Englisch, Französisch, Deutsch)
- **Erweiterbare Architektur** mit benutzerdefinierten Rollen und Modulen

## Installation

### Voraussetzungen

- Ansible 2.9 oder höher
- Python 3.8 oder höher
- NetBox 3.0 oder höher
- Administrativer Zugriff auf Zielsysteme

### Installationsschritte

1. **Repository klonen**
   ```bash
   git clone https://github.com/pbonny/netbox-ansible.git
   cd netbox-ansible
   ```

2. **Python-Abhängigkeiten installieren**
   ```bash
   pip install -r requirements.txt
   ```

3. **NetBox-Verbindung konfigurieren**
   ```bash
   cp config/netbox.yml.example config/netbox.yml
   # config/netbox.yml mit Ihren NetBox-Anmeldeinformationen bearbeiten
   ```

4. **Verbindung testen**
   ```bash
   ansible-playbook playbooks/test_connection.yml
   ```

## Konfiguration

### NetBox-Konfiguration

Bearbeiten Sie `config/netbox.yml`:

```yaml
netbox_url: "https://ihre-netbox-instanz.com"
netbox_token: "ihr-api-token"
netbox_ssl_verify: true
default_site: "Hauptbüro"
default_tenant: "IT-Abteilung"
```

### Ansible-Konfiguration

Die Datei `ansible.cfg` enthält optimierte Einstellungen für die NetBox-Integration:

- Fakt-Caching für bessere Leistung
- Verbindungspersistenz für schnellere Ausführung
- Benutzerdefinierte Callback-Plugins für besseres Logging

### Inventarkonfiguration

Konfigurieren Sie Ihre Infrastruktur in `inventory/hosts`:

```ini
[webserver]
web01.example.com ansible_host=192.168.1.10 site=Haupt role=WebServer
web02.example.com ansible_host=192.168.1.11 site=Haupt role=WebServer

[datenbanken]
db01.example.com ansible_host=192.168.1.20 site=Haupt role=Datenbank
```

## Nutzung

### Grundlegende Operationen

1. **Gesamte Infrastruktur nach NetBox initialisieren**
   ```bash
   ansible-playbook playbooks/init_infrastructure.yml
   ```

2. **Einzelnen Host hinzufügen**
   ```bash
   ansible-playbook playbooks/add_host.yml -e "hostname=neuer-server" -e "host_ip=192.168.1.100"
   ```

3. **Inventar von NetBox synchronisieren**
   ```bash
   ansible-playbook playbooks/sync_from_netbox.yml
   ```

4. **Sicherheitsbewertung durchführen**
   ```bash
   ansible-playbook playbooks/vulnerability_scan.yml
   ```

### Erweiterte Nutzung

#### Benutzerdefinierte Gerätetypen

Definieren Sie benutzerdefinierte Gerätetypen in Gruppenvariablen:

```yaml
# inventory/group_vars/all.yml
device_type_mapping:
  load_balancer: "Load Balancer"
  firewall: "Firewall"
  storage: "Storage Array"
```

#### Benutzerdefinierte Felder

Fügen Sie benutzerdefinierte Felder zu NetBox-Geräten hinzu:

```yaml
# inventory/host_vars/hostname.yml
device_custom_fields:
  warranty_expiry: "2025-12-31"
  support_contract: "Premium"
  environment: "Produktion"
```

## Playbooks

### Verfügbare Playbooks

| Playbook | Zweck | Variablen |
|----------|-------|-----------|
| `init_infrastructure.yml` | Alle Hosts zu NetBox initialisieren | Keine |
| `add_host.yml` | Einzelnen Host zu NetBox hinzufügen | `hostname`, `host_ip`, `host_role` |
| `sync_from_netbox.yml` | Inventar von NetBox synchronisieren | Keine |
| `vulnerability_scan.yml` | Sicherheits-Schwachstellenbewertung | `scan_types` |
| `network_discovery.yml` | Netzwerk-Topologie-Erkennung | `scan_range` |
| `ip_management.yml` | IP-Adressenverwaltung | `network_cidr` |

### Playbooks ausführen

```bash
# Mit benutzerdefinierten Variablen
ansible-playbook playbooks/add_host.yml \
  -e "hostname=web03" \
  -e "host_ip=192.168.1.12" \
  -e "host_role=WebServer"

# Auf bestimmte Hosts beschränken
ansible-playbook playbooks/vulnerability_scan.yml --limit webserver

# Trockenlauf
ansible-playbook playbooks/init_infrastructure.yml --check
```

## Rollen

### netbox_inventory

Verwaltet die Erstellung und Verwaltung von Geräten in NetBox.

**Aufgaben:**
- Geräte erstellen/aktualisieren
- Netzwerk-Schnittstellen konfigurieren
- IP-Adressen zuweisen

**Variablen:**
```yaml
netbox_default_device_role: "Server"
netbox_default_site: "Hauptbüro"
device_type_mapping:
  ubuntu: "Server"
  cisco: "Network Switch"
```

### system_info

Sammelt umfassende Systeminformationen.

**Aufgaben:**
- Hardware-Inventar
- Software-Pakete
- Netzwerkkonfiguration
- Laufende Dienste

**Gesammelte Daten:**
- CPU, Speicher, Festplatteninformationen
- OS-Version und Architektur
- Netzwerk-Schnittstellen und IP-Adressen
- Installierte Pakete und Dienste

### netbox_management

Erweiterte NetBox-Verwaltungsfunktionen.

**Aufgaben:**
- IP-Adressenverwaltung
- Netzwerk- und VLAN-Erstellung
- Benutzerdefinierte Feld-Updates
- Gerätebeziehungen

### vulnerability_scan

Sicherheitsbewertung und Schwachstellenerkennung.

**Aufgaben:**
- Port-Scanning
- Paket-Schwachstellenprüfungen
- Sicherheitsupdate-Erkennung
- Berichterstellung

## Erweiterte Funktionen

### Dynamisches Inventar

Generieren Sie Inventar direkt von NetBox:

```bash
ansible-playbook playbooks/sync_from_netbox.yml
ansible-inventory -i inventory/generated_from_netbox.yml --list
```

### Benutzerdefinierte Module

Die Sammlung enthält benutzerdefinierte Ansible-Module für NetBox:

- `netbox_device_info`
- `netbox_ip_available`
- `netbox_vlan_group`

### Ereignisgesteuerte Automatisierung

Integrieren Sie mit NetBox-Webhooks für automatisierte Antworten:

```yaml
# webhook_handler.yml
- name: NetBox-Webhook verarbeiten
  hosts: localhost
  tasks:
    - name: Geräte-Erstellungsereignis verarbeiten
      debug:
        msg: "Gerät {{ webhook.data.name }} erstellt"
```

## Fehlerbehebung

### Häufige Probleme

1. **Verbindungs-Timeouts**
   - NetBox-URL und Token überprüfen
   - SSL-Zertifikatseinstellungen überprüfen
   - Timeout-Werte in ansible.cfg erhöhen

2. **Zugriff verweigert**
   - Sicherstellen, dass Ansible-Benutzer sudo-Zugriff hat
   - SSH-Schlüsselberechtigungen überprüfen
   - NetBox-API-Token-Berechtigungen überprüfen

3. **Modul nicht gefunden**
   - Erforderliche Python-Pakete installieren
   - Ansible-Versionskompatibilität überprüfen
   - Rollenpfade in ansible.cfg überprüfen

### Debug-Modus

Ausführliche Protokollierung aktivieren:

```bash
ansible-playbook playbook.yml -vvv
```

### Protokolldateien

Überprüfen Sie Protokolldateien für detaillierte Informationen:

- `logs/ansible.log` - Ansible-Ausführungsprotokolle
- `logs/netbox-ansible.log` - NetBox-Integrationsprotokolle
- `reports/` - Generierte Berichte und Bewertungen

## Mitwirken

Wir begrüßen Beiträge! Bitte folgen Sie diesen Richtlinien:

1. Repository forken
2. Feature-Branch erstellen
3. Änderungen vornehmen
4. Tests hinzufügen, falls zutreffend
5. Pull Request einreichen

### Entwicklungseinrichtung

```bash
# Entwicklungsabhängigkeiten installieren
pip install -r requirements-dev.txt

# Tests ausführen
pytest tests/

# Code linten
flake8 roles/ playbooks/
black roles/ playbooks/
```

### Codierungsstandards

- PEP 8 für Python-Code befolgen
- YAML-Best Practices verwenden
- Dokumentation für neue Funktionen hinzufügen
- Beispiele in README-Dateien aufnehmen

---

*Für weitere Informationen besuchen Sie das [Projekt-Repository](https://github.com/pbonny/netbox-ansible)*