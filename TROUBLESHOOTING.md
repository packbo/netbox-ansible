# Troubleshooting Guide / Guide de Dépannage / Fehlerbehebungsleitfaden

## Common Issues / Problèmes Courants / Häufige Probleme

### Connection Issues / Problèmes de Connexion / Verbindungsprobleme

#### NetBox API Connection Failed / Échec de Connexion API NetBox / NetBox-API-Verbindung fehlgeschlagen

**Symptoms / Symptômes / Symptome:**
```
fatal: [localhost]: FAILED! => {"changed": false, "msg": "Failed to connect to NetBox API"}
```

**Solutions / Solutions / Lösungen:**

1. **Verify NetBox URL and token / Vérifier l'URL et le jeton NetBox / NetBox-URL und Token überprüfen**
   ```bash
   # Test connection
   curl -H "Authorization: Token YOUR_TOKEN" https://your-netbox.com/api/status/
   ```

2. **Check SSL certificate / Vérifier le certificat SSL / SSL-Zertifikat überprüfen**
   ```yaml
   # config/netbox.yml
   netbox_ssl_verify: false  # Only for testing
   ```

3. **Firewall issues / Problèmes de pare-feu / Firewall-Probleme**
   ```bash
   # Test connectivity
   telnet your-netbox.com 443
   ```

#### SSH Connection Issues / Problèmes de Connexion SSH / SSH-Verbindungsprobleme

**Symptoms / Symptômes / Symptome:**
```
UNREACHABLE! => {"changed": false, "msg": "SSH connection failed"}
```

**Solutions / Solutions / Lösungen:**

1. **Check SSH key / Vérifier la clé SSH / SSH-Schlüssel überprüfen**
   ```bash
   ssh -i ~/.ssh/ansible_key user@host
   ```

2. **Verify user permissions / Vérifier les permissions utilisateur / Benutzerberechtigungen überprüfen**
   ```bash
   ansible all -i inventory/hosts -m command -a "whoami"
   ```

3. **Test with verbose output / Tester avec sortie verbose / Mit ausführlicher Ausgabe testen**
   ```bash
   ansible-playbook playbook.yml -vvv
   ```

### Permission Issues / Problèmes de Permissions / Berechtigungsprobleme

#### Sudo Access Denied / Accès Sudo Refusé / Sudo-Zugriff verweigert

**Symptoms / Symptômes / Symptome:**
```
fatal: [host]: FAILED! => {"changed": false, "msg": "sudo: a password is required"}
```

**Solutions / Solutions / Lösungen:**

1. **Configure passwordless sudo / Configurer sudo sans mot de passe / Passwortloses sudo konfigurieren**
   ```bash
   # Edit sudoers file
   sudo visudo
   ansible_user ALL=(ALL) NOPASSWD: ALL
   ```

2. **Use ansible_become_pass / Utiliser ansible_become_pass / ansible_become_pass verwenden**
   ```bash
   ansible-playbook playbook.yml -e "ansible_become_pass=your_password"
   ```

#### NetBox Token Permissions / Permissions du Jeton NetBox / NetBox-Token-Berechtigungen

**Symptoms / Symptômes / Symptome:**
``{"detail": "Authentication credentials were not provided."}``

**Solutions / Solutions / Lösungen:**

1. **Check token permissions / Vérifier les permissions du jeton / Token-Berechtigungen überprüfen**
   - Ensure token has read/write permissions for relevant models
   - Verify token is not expired

2. **Create new token / Créer un nouveau jeton / Neuen Token erstellen**
   ```python
   # In NetBox UI: Admin > Tokens > Add
   # Grant necessary permissions
   ```

### Performance Issues / Problèmes de Performance / Leistungsprobleme

#### Slow Execution / Exécution Lente / Langsame Ausführung

**Solutions / Solutions / Lösungen:**

1. **Enable fact caching / Activer le cache des faits / Fact-Caching aktivieren**
   ```ini
   # ansible.cfg
   [defaults]
   fact_caching = jsonfile
   fact_caching_connection = ./facts
   fact_caching_timeout = 86400
   ```

2. **Increase forks / Augmenter le nombre de forks / Forks erhöhen**
   ```ini
   # ansible.cfg
   [defaults]
   forks = 20
   ```

3. **Use pipelining / Utiliser le pipelining / Pipelining verwenden**
   ```ini
   # ansible.cfg
   [ssh_connection]
   pipelining = True
   ```

### Module Issues / Problèmes de Modules / Modulprobleme

#### Module Not Found / Module Non Trouvé / Modul nicht gefunden

**Symptoms / Symptômes / Symptome:**
```
ERROR! couldn't resolve module/action 'netbox_device'
```

**Solutions / Solutions / Lösungen:**

1. **Install required collections / Installer les collections requises / Erforderliche Sammlungen installieren**
   ```bash
   ansible-galaxy collection install netbox.netbox
   ```

2. **Check library path / Vérifier le chemin de la bibliothèque / Bibliothekspfad überprüfen**
   ```ini
   # ansible.cfg
   [defaults]
   library = ./library
   ```

#### Python Dependencies / Dépendances Python / Python-Abhängigkeiten

**Symptoms / Symptômes / Symptome:**
```
ModuleNotFoundError: No module named 'pynetbox'
```

**Solutions / Solutions / Lösungen:**

1. **Install dependencies / Installer les dépendances / Abhängigkeiten installieren**
   ```bash
   pip install -r requirements.txt
   ```

2. **Check Python path / Vérifier le chemin Python / Python-Pfad überprüfen**
   ```bash
   which python
   python -c "import pynetbox; print('OK')"
   ```

## Debugging Techniques / Techniques de Débogage / Debug-Techniken

### Enable Verbose Logging / Activer le Logging Verbose / Ausführliche Protokollierung aktivieren

```bash
# Different verbosity levels
ansible-playbook playbook.yml -v          # Basic
ansible-playbook playbook.yml -vv         # More detailed
ansible-playbook playbook.yml -vvv        # Very detailed
ansible-playbook playbook.yml -vvvv       # Connection debugging
```

### Use Check Mode / Utiliser le Mode Check / Check-Modus verwenden

```bash
# Dry run - no changes made
ansible-playbook playbook.yml --check --diff
```

### Debug Variables / Déboguer les Variables / Variablen debuggen

```yaml
- name: Debug all variables
  debug:
    var: hostvars[inventory_hostname]
    verbosity: 2

- name: Debug specific variable
  debug:
    msg: "Variable value: {{ my_variable }}"
```

### Step-by-Step Execution / Exécution Pas-à-Pas / Schrittweise Ausführung

```bash
# Start at specific task
ansible-playbook playbook.yml --start-at-task="task name"

# Run specific task
ansible-playbook playbook.yml --step --tags=debug
```

## Log Analysis / Analyse des Logs / Protokollanalyse

### Ansible Logs / Journaux Ansible / Ansible-Protokolle

```bash
# Check ansible log
tail -f logs/ansible.log

# Search for errors
grep "ERROR" logs/ansible.log
```

### NetBox Logs / Journaux NetBox / NetBox-Protokolle

```bash
# NetBox application logs
tail -f /opt/netbox/netbox/logs/netbox.log

# Check API requests
grep "POST\|PUT\|DELETE" /opt/netbox/netbox/logs/netbox.log
```

### System Logs / Journaux Système / Systemprotokolle

```bash
# System logs
journalctl -u ansible-pull
tail -f /var/log/syslog | grep ansible
```

## Performance Optimization / Optimisation des Performances / Leistungsoptimierung

### Connection Optimization / Optimisation de Connexion / Verbindungsoptimierung

```ini
# ansible.cfg
[defaults]
host_key_checking = False
timeout = 30
gather_subset = !facter

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
```

### Fact Caching / Cache des Faits / Fact-Caching

```ini
# ansible.cfg
[defaults]
fact_caching = redis
fact_caching_connection = localhost:6379:0
fact_caching_timeout = 86400
```

### Parallel Execution / Exécution Parallèle / Parallele Ausführung

```yaml
# Use serial for controlled execution
- hosts: all
  serial: 30%  # Process 30% of hosts at a time
  tasks:
    - name: Task
      debug:
        msg: "Processing {{ inventory_hostname }}"
```

## Getting Help / Obtenir de l'Aide / Hilfe erhalten

### Community Resources / Ressources Communautaires / Community-Ressourcen

- **GitHub Issues**: https://github.com/pbonny/netbox-ansible/issues
- **Ansible Documentation**: https://docs.ansible.com/
- **NetBox Documentation**: https://netbox.readthedocs.io/

### Creating Bug Reports / Créer des Rapports de Bogue / Fehlerberichte erstellen

When reporting issues, include / Lors du signalement de problèmes, inclure / Bei der Meldung von Problemen einschließen:

1. **Environment information / Informations sur l'environnement / Umgebungsinformationen**
   - Ansible version
   - NetBox version
   - Python version
   - Operating system

2. **Error messages / Messages d'erreur / Fehlermeldungen**
   - Full error output
   - Verbose logs (-vvv)

3. **Steps to reproduce / Étapes pour reproduire / Schritte zur Reproduktion**
   - Command used
   - Inventory configuration
   - Expected vs actual behavior

---

*Still having trouble? Check the [GitHub Issues](https://github.com/pbonny/netbox-ansible/issues) for similar problems or create a new one.*