# Development Guide / Guide de Développement / Entwicklungshandbuch

## Getting Started / Pour Commencer / Erste Schritte

### Development Environment Setup / Configuration de l'Environnement de Développement / Entwicklungsumgebung einrichten

```bash
# Clone the repository
git clone https://github.com/pbonny/netbox-ansible.git
cd netbox-ansible

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install
```

### Testing / Tests / Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_netbox_integration.py

# Run with coverage
pytest --cov=roles --cov-report=html

# Run integration tests
pytest tests/integration/ -v
```

### Code Quality / Qualité du Code / Codequalität

```bash
# Lint Python files
flake8 roles/ playbooks/ --max-line-length=120

# Format code
black roles/ playbooks/

# Check YAML syntax
yamllint roles/ playbooks/ inventory/

# Ansible lint
ansible-lint playbooks/ roles/
```

## Architecture Overview / Vue d'Architecture / Architekturübersicht

### Directory Structure / Structure des Répertoires / Verzeichnisstruktur

```
netbox-ansible/
├── inventory/                 # Ansible inventory files
│   ├── group_vars/          # Group variables
│   ├── host_vars/           # Host variables
│   └── hosts                # Static inventory
├── roles/                   # Ansible roles
│   ├── netbox_inventory/    # NetBox device management
│   ├── system_info/         # System information gathering
│   ├── netbox_management/   # Advanced NetBox operations
│   └── vulnerability_scan/  # Security scanning
├── playbooks/               # Main playbooks
├── config/                  # Configuration files
├── scripts/                 # Utility scripts
├── docs/                    # Documentation
├── tests/                   # Test files
└── library/                 # Custom Ansible modules
```

### Data Flow / Flux de Données / Datenfluss

```
[Ansible Controller] → [Target Systems] → [NetBox API]
        ↓                      ↓              ↓
   [Playbooks] → [System Facts] → [Inventory Sync]
        ↓                      ↓              ↓
   [Roles] → [Data Processing] → [NetBox Objects]
```

## Module Development / Développement de Modules / Modulentwicklung

### Custom Ansible Modules / Modules Ansible Personnalisés / Benutzerdefinierte Ansible-Module

```python
#!/usr/bin/python
# Example: library/netbox_device_info.py

from ansible.module_utils.basic import AnsibleModule
import pynetbox

def main():
    module_args = dict(
        netbox_url=dict(type='str', required=True),
        netbox_token=dict(type='str', required=True, no_log=True),
        device_name=dict(type='str', required=True),
    )

    module = AnsibleModule(
        argument_spec=module_args,
        supports_check_mode=True
    )

    # Connect to NetBox
    nb = pynetbox.api(module.params['netbox_url'], token=module.params['netbox_token'])
    
    # Get device information
    device = nb.dcim.devices.get(name=module.params['device_name'])
    
    if device:
        module.exit_json(changed=False, device=device.serialize())
    else:
        module.fail_json(msg=f"Device {module.params['device_name']} not found")

if __name__ == '__main__':
    main()
```

### Role Development / Développement de Rôles / Rollenentwicklung

#### Task Structure / Structure des Tâches / Aufgabenstruktur

```yaml
# roles/example/tasks/main.yml
---
- name: Include OS-specific tasks
  include_tasks: "{{ ansible_os_family }}.yml"

- name: Validate configuration
  assert:
    that:
      - required_variable is defined
    fail_msg: "Required variable not set"
    success_msg: "Configuration validated"

- name: Main task
  example_module:
    parameter: "{{ value }}"
  register: result
  notify: restart service
```

#### Variable Management / Gestion des Variables / Variablenverwaltung

```yaml
# roles/example/vars/main.yml
---
default_values:
  timeout: 30
  retries: 3

# roles/example/vars/Debian.yml
---
package_name: "apache2"
service_name: "apache2"

# roles/example/vars/RedHat.yml
---
package_name: "httpd"
service_name: "httpd"
```

## Best Practices / Meilleures Pratiques / Best Practices

### Security / Sécurité / Sicherheit

1. **Never commit secrets** / Ne jamais committer de secrets / Niemals Geheimnisse committen
2. **Use Ansible Vault** / Utiliser Ansible Vault / Ansible Vault verwenden
3. **Implement least privilege** / Implémenter le principe du moindre privilège / Least Privilege implementieren
4. **Validate inputs** / Valider les entrées / Eingaben validieren

### Performance / Performance / Leistung

1. **Use fact caching** / Utiliser le cache des faits / Fact-Caching verwenden
2. **Implement parallelism** / Implémenter le parallélisme / Parallelismus implementieren
3. **Optimize API calls** / Optimiser les appels API / API-Aufrufe optimisieren
4. **Use idempotent operations** / Utiliser des opérations idempotentes / Idempotente Operationen verwenden

### Maintainability / Maintenabilité / Wartbarkeit

1. **Follow naming conventions** / Suivre les conventions de nommage / Namenskonventionen folgen
2. **Document everything** / Documenter tout / Alles dokumentieren
3. **Write tests** / Écrire des tests / Tests schreiben
4. **Use version tags** / Utiliser des étiquettes de version / Version-Tags verwenden

## Debugging / Débogage / Fehlersuche

### Common Issues / Problèmes Courants / Häufige Probleme

#### Connection Issues / Problèmes de Connexion / Verbindungsprobleme

```bash
# Enable debug logging
ansible-playbook playbook.yml -vvv

# Test NetBox connection
curl -H "Authorization: Token $NETBOX_TOKEN" https://netbox.example.com/api/dcim/devices/

# Check SSL certificate
openssl s_client -connect netbox.example.com:443
```

#### Permission Issues / Problèmes de Permissions / Berechtigungsprobleme

```bash
# Check Ansible user permissions
ansible all -i inventory/hosts -m command -a "whoami"

# Test sudo access
ansible all -i inventory/hosts -m command -a "sudo whoami"

# Check file permissions
ls -la ~/.ssh/
```

### Debug Techniques / Techniques de Débogage / Debug-Techniken

```yaml
# Add debug tasks
- name: Debug variable values
  debug:
    var: variable_name
    verbosity: 2

# Use assert for validation
- name: Validate prerequisites
  assert:
    that:
      - ansible_os_family == "Debian"
      - ansible_memtotal_mb >= 2048
    fail_msg: "System requirements not met"
    success_msg: "System validation passed"

# Check mode for testing
ansible-playbook playbook.yml --check --diff
```

## Contributing Guidelines / Directives de Contribution / Richtlinien für Beiträge

### Pull Request Process / Processus de Pull Request / Pull-Request-Prozess

1. **Fork repository** / Forker le dépôt / Repository forken
2. **Create feature branch** / Créer une branche de fonctionnalité / Feature-Branch erstellen
3. **Make changes** / Apporter des modifications / Änderungen vornehmen
4. **Add tests** / Ajouter des tests / Tests hinzufügen
5. **Update documentation** / Mettre à jour la documentation / Dokumentation aktualisieren
6. **Submit PR** / Soumettre une PR / PR einreichen

### Code Review Checklist / Liste de Vérification de Revue de Code / Code-Review-Checkliste

- [ ] Code follows style guidelines / Le code suit les directives de style / Code folgt Stilrichtlinien
- [ ] Tests are included and passing / Les tests sont inclus et passent / Tests sind enthalten und erfolgreich
- [ ] Documentation is updated / La documentation est mise à jour / Dokumentation ist aktualisiert
- [ ] No hardcoded secrets / Pas de secrets en dur / Keine fest codierten Geheimnisse
- [ ] Error handling is appropriate / La gestion des erreurs est appropriée / Fehlerbehandlung ist angemessen

---

*Happy coding! / Bon codage! / Viel Spaß beim Programmieren!*