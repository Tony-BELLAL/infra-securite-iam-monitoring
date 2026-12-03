![Virtualisation](https://img.shields.io/badge/Virtualisation-XCP--ng-blue)
![Sécurité & IAM](https://img.shields.io/badge/S%C3%A9curit%C3%A9-AD%20%7C%20Keycloak%20%7C%20Teleport-red)
![Supervision](https://img.shields.io/badge/Supervision-Zabbix%20%7C%20Grafana-orange)
![Statut](https://img.shields.io/badge/Statut-Document%C3%A9-brightgreen)

# Infrastructure Virtualisée, Sécurité, IAM & Supervision

# Objectif du Projet

Ce dépôt documente la conception, le déploiement et le durcissement d'une infrastructure Système d'Information (SI) virtualisée sous **XCP-ng**.

L'objectif principal est de **sécuriser l'accès aux applications internes et aux machines virtuelles** grâce à une défense en profondeur :

**Cloisonnement réseau strict** entre les zones exposées (DMZ), le cœur du SI (LAN) et l'administration.

**Contrôle d'accès centralisé** via Reverse Proxy, authentification unifiée (Keycloak SSO / Active Directory) et tunnel VPN.

**Administration privilégiée auditée** via un bastion Zero-Trust

**Teleport** remplaçant les accès SSH/RDP directs.

**Industrialisation des déploiements** et **observabilité temps réel**

# Structure de la Documentation

| **Document** | **Périmètre & Contenu** |
| --- | --- |
| docs.md | Architecture Générale & Résilience : Schéma global des flux, plan d'adressage anonymisé, justifications techniques, sauvegardes et Plan de Reprise d'Activité (PRA). |
| automatisation.md | Provisionnement sur XCP-ng : Préparation des templates OS, déploiement automatisé Linux (Cloud-Init) et Windows Server (Cloudbase-Init / Sysprep). |
| reseau-et-flux.md | Réseau & Matrice des Flux : Segmentation VLAN, DNS interne, Reverse Proxy, Proxy sortant, VPN, matrice pare-feu (DENY ALL par défaut) et fermeture des ports. |
| securite-iam.md | Sécurité, IAM & Durcissement : Fédération Active Directory / Keycloak (SSO), bastion Teleport, audit AD avec PingCastle et protection active Fail2ban. |
| supervision.md | Observabilité & Alerting : Collecte de métriques via Zabbix, tableaux de bord Grafana, seuils de criticité et procédure de réponse à incident. |

# Stack Technique

**Hyperviseur & Gestion :**

XCP-ng, Xen Orchestra

**Automatisation & Provisionnement :**

Cloud-Init (Linux), Cloudbase-Init & Sysprep (Windows Server)

**Réseau & Exposition :**

Pare-feu périmétrique, Reverse Proxy (terminaison TLS), Proxy sortant, Passerelle VPN, DNS interne

**Identités, Accès & Sécurité :**

Active Directory, Keycloak (OIDC/SAML), Bastion Teleport, PingCastle, Fail2ban

**Supervision & Métrologie :**

Zabbix Server / Agent 2, Grafana

# Note de Sécurité

Toutes les adresses IP, noms de domaine, clés publiques et configurations présentés dans cette documentation ont été **anonymisés** afin de préserver la confidentialité des environnements réels tout en illustrant fidèlement l'architecture mise en œuvre.
