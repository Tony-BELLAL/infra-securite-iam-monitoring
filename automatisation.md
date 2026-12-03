# Automatisation & Provisionnement sur XCP-ng (Linux & Windows)

## 1. Objectif & Architecture d'Automatisation

Pour éviter les installations manuelles répétitives et garantir des configurations homogènes, le déploiement des machines virtuelles sur l'hyperviseur **XCP-ng** (piloté via **Xen Orchestra**) est automatisé grâce à l'utilisation de **templates OS** et d'injections de configuration au premier démarrage :

* **Machines Linux (Debian / Ubuntu) :** Provisionnement via **Cloud-Init** (via lecteur `ConfigDrive` / `NoCloud` généré par Xen Orchestra).
* **Machines Windows Server :** Provisionnement via **Cloudbase-Init** couplé à **Sysprep** pour la généralisation du système (SID unique, nommage, configuration réseau et jonction au domaine).

### Bénéfices opérationnels
* **Rapidité :** Déploiement d'une VM opérationnelle (réseau, sécurité, agents) en quelques minutes.
* **Standardisation :** Configuration système identique sur l'ensemble du parc (DMZ, Administration, Cœur du SI).
* **Zéro secret en dur :** Injection dynamique des clés SSH, mots de passe temporaires et paramètres réseau lors du clonage.

---

## 2. Préparation des Templates sur XCP-ng

### A. Template Linux (Cloud-Init)
1. Installation minimale de l'OS (ex. Debian / Ubuntu Server) sans interface graphique.
2. Installation des **XenServer / XCP-ng Guest Tools** (`xe-guest-utilities`) pour la remontée des métriques et la gestion propre de l'arrêt/redémarrage.
3. Installation de **`cloud-init`** et nettoyage de l'image avant conversion en template :
   ```bash
   sudo cloud-init clean --logs
   sudo truncate -s 0 /etc/machine-id
   sudo rm -f /var/lib/dbus/machine-id
   sudo shutdown -h now

 * Conversion de la VM arrêtée en Template dans Xen Orchestra.
B. Template Windows Server (Cloudbase-Init + Sysprep)
 * Installation de Windows Server et application des mises à jour critiques.
 * Installation des XCP-ng Windows PV Drivers (pilotes paravirtualisés réseau et stockage) et de l'agent Zabbix.
 * Installation de Cloudbase-Init (équivalent Cloud-Init pour Windows) avec exécution automatique au démarrage.
 * Lancement de Sysprep (/generalize /oobe /shutdown) afin de réinitialiser le SID et préparer le clonage, puis conversion en Template dans Xen Orchestra.
3. Exemples de Configurations Automatisées (Anonymisées)
A. Cloud-Init pour VM Linux (user-data.yaml)
#cloud-config
hostname: srv-linux-01
manage_etc_hosts: true
timezone: Europe/Paris

users:
  - name: admin-infra
    groups: sudo
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    lock_passwd: true
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExempleClePubliqueAnonymisee admin@infra

package_update: true
package_upgrade: true

packages:
  - curl
  - vim
  - ufw
  - fail2ban
  - zabbix-agent2

runcmd:
  - systemctl enable --now fail2ban
  - systemctl enable --now zabbix-agent2
  - sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
  - sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
  - systemctl restart sshd

B. Cloudbase-Init pour VM Windows Server (user-data.ps1)
#ps1_sysnative
# Configuration réseau, durcissement de base et jonction Active Directory

# 1. Renommage de la machine si nécessaire
$NewHostname = "SRV-WIN-01"
if ($env:COMPUTERNAME -ne$NewHostname) {
    Rename-Computer -NewName $NewHostname -Force
}

# 2. Activation du pare-feu Windows sur tous les profils
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True

# 3. Démarrage automatique de l'agent de supervision Zabbix
Set-Service -Name "Zabbix Agent 2" -StartupType Automatic
Start-Service -Name "Zabbix Agent 2"

# 4. Jonction au domaine Active Directory (identifiants injectés via coffre/variables sécurisées)
# Add-Computer -DomainName "infra.local" -OUPath "OU=Serveurs,DC=infra,DC=local" -Credential $Cred -Restart -Force

4. Workflow Complet de Déploiement
 * Sélection du Template dans Xen Orchestra (Template-Linux-CloudInit ou Template-WinServer-Cloudbase).
 * Attribution des ressources & VLAN : Choix du vCPU, de la RAM, du stockage et de l'interface réseau (DMZ, LAN ou Administration).
 * Injection des configurations : Association du fichier user-data (système/services) et network-config (IP statique, passerelle, DNS interne).
 * Post-déploiement & Vérification :
   * Contrôle de la résolution DNS interne (infra.local).
   * Enregistrement de l'hôte dans le bastion Teleport pour l'administration sécurisée.
   * Validation de la remontée des métriques dans Zabbix et Grafana.

Dis-moi si cette version de **`automatisation.md`** te convient ou si tu utilises un outil complémentaire (comme Terraform ou Ansible avec Xen Orchestra) à intégrer dedans avant de passer à **`reseau-et-flux.md`**.

<FollowUp label="On passe maintenant à la rédaction complète du fichier reseau-et-flux.md ?" query="Oui, automatisation.md est parfait. Rédige maintenant le contenu complet pour reseau-et-flux.md."/>


