# Réseau, Segmentation & Matrice des Flux

## 1. Architecture Réseau & Services

L'infrastructure repose sur une segmentation stricte par zones afin d'isoler les services exposés en DMZ, les ressources internes du Système d'Information (SI) et les accès d'administration. Aucune machine interne n'est directement joignable depuis Internet.

### Rôle des briques réseau

- **DNS Interne :** Résolution des noms de domaine internes (`infra.local`) pour l'ensemble du parc (Active Directory, applications, supervision) et transfert des requêtes externes vers les résolveurs amont.
- **Reverse Proxy (DMZ) :** Point d'entrée unique pour les flux HTTP/HTTPS entrants. Il assure la terminaison TLS (certificats SSL), masque la topologie interne, vérifie les sessions auprès de Keycloak et redirige les requêtes vers les applications autorisées.
- **Serveur Web (DMZ) :** Hébergement des portails et applications web exposés derrière le Reverse Proxy.
- **Proxy Sortant (DMZ) :** Contrôle, filtrage et journalisation des accès Internet sortants depuis les serveurs internes (téléchargement de mises à jour, accès aux dépôts officiels).
- **Passerelle VPN :** Tunnel chiffré obligatoire pour les utilisateurs et administrateurs en mobilité souhaitant accéder aux ressources internes ou au bastion d'administration.

---

## 2. Plan d'Adressage & Segmentation (Anonymisé)

| Zone / VLAN | Sous-réseau | Passerelle | Rôle & Services hébergés |
| --- | --- | --- | --- |
| **ADMIN** | `10.10.10.0/24` | `10.10.10.254` | Bastion **Teleport**, rebond d'administration sécurisé |
| **SERVEURS (SI)** | `10.10.20.0/24` | `10.10.20.254` | **Active Directory**, **DNS**, **Keycloak**, **VMs Applications**, **Zabbix**, **Grafana** |
| **DMZ** | `10.10.30.0/24` | `10.10.30.254` | **Reverse Proxy**, **Serveur Web**, **Proxy Sortant**, **Fail2ban** |
| **VPN** | `10.10.99.0/24` | `10.10.99.254` | Pool d'adresses dynamiques attribuées aux clients distants authentifiés |

---

## 3. Matrice des Flux (Pare-feu Périmétrique & Inter-Zones)

La politique de filtrage repose sur le principe du moindre privilège : **tout flux non explicitement autorisé est bloqué par défaut (`DENY ALL`)**.

| Source | Destination | Port / Protocole | Service / Usage | Action |
| --- | --- | --- | --- | --- |
| Internet (Externe) | Reverse Proxy (DMZ) | `443 / TCP` | Accès HTTPS aux applications publiées | **AUTORISÉ** |
| Internet (Externe) | Passerelle VPN | `1194 / UDP` *(ou WireGuard)* | Connexion tunnel VPN distant | **AUTORISÉ** |
| Reverse Proxy (DMZ) | Serveur Web (DMZ) | `80 / 443 TCP` | Routage applicatif interne DMZ | **AUTORISÉ** |
| Reverse Proxy (DMZ) | VMs Applications (SI) | `443 / 8080 TCP` | Exposition contrôlée des apps internes | **AUTORISÉ** |
| Reverse Proxy (DMZ) | Keycloak (SI) | `443 / TCP` | Authentification et validation SSO | **AUTORISÉ** |
| Pool VPN (`10.10.99.0/24`) | Bastion Teleport (ADMIN) | `443 / 3022 TCP` | Accès au portail et tunnel SSH/RDP bastion | **AUTORISÉ** |
| Bastion Teleport (ADMIN) | Zone SI & Zone DMZ | `22 / 3389 TCP` | Administration SSH / RDP auditée | **AUTORISÉ** |
| Serveurs SI & DMZ | Active Directory / DNS (SI) | `53 / 88 / 389 / 636` | Résolution DNS, Kerberos, LDAP(S) | **AUTORISÉ** |
| Serveurs SI & DMZ | Proxy Sortant (DMZ) | `3128 / TCP` | Accès Internet filtré (mises à jour OS/paquets) | **AUTORISÉ** |
| Zabbix Server (SI) | Toutes les zones | `10050 / TCP` | Collecte des métriques agents Zabbix | **AUTORISÉ** |
| Internet / DMZ | Zone SI (hors flux ci-dessus) | `Tous ports` | Isolation stricte du cœur de réseau | **BLOQUÉ** |

---

## 4. Durcissement Réseau & Fermeture des Ports

- **Surface d'attaque minimale :** Vérification systématique des ports en écoute après chaque déploiement (`ss -tulnp` sous Linux, `Get-NetTCPConnection` sous Windows) et désactivation des services réseau inutiles.
- **Pare-feu hôte (Défense en profondeur) :** Activation des pare-feu locaux (`UFW` / Pare-feu Windows) sur chaque VM en complément du pare-feu périmétrique, afin de restreindre les connexions entrantes aux seules adresses IP légitimes (Bastion Teleport, Zabbix, Reverse Proxy).
- **Protection contre le scan et la force brute :** Couplage du filtrage réseau avec **Fail2ban** sur les services exposés pour bannir automatiquement les adresses IP malveillantes.
