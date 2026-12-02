# Infrastructure Complète — Systèmes, Réseaux, Sécurité & Supervision

Projet scolaire d'architecture, de déploiement et de sécurisation d'une infrastructure complète, couvrant la virtualisation, les services réseaux, la gestion des identités, le contrôle d'accès, le durcissement, la supervision et la résilience.

## Architecture & Périmètre Technique

* **Systèmes & Réseaux**
  * Virtualisation et déploiement automatisé de machines virtuelles via **Cloud-Init**
  * Annuaire centralisé **Active Directory** et résolution de noms (**DNS**)
  * Hébergement **Serveur Web**, **Proxy** et **Reverse Proxy**
  * Accès distants sécurisés via **VPN**, **règles Firewall** et **fermeture des ports** non nécessaires
* **Cybersécurité & Gestion des Identités (IAM)**
  * Gestion des identités et authentification centralisée (**Keycloak**)
  * Accès privilégié et traçabilité des sessions d'administration (**Teleport**)
  * Audit de sécurité Active Directory et plan de remédiation (**PingCastle**)
  * Prévention des attaques par force brute et durcissement système (**Fail2ban**)
* **Résilience & Supervision**
  * Politique de **sauvegarde**, **réplication** et **redondance** des services critiques
  * Supervision temps réel, métrologie et alertes avec **Zabbix** et **Grafana**

## Organisation du Dépôt

```text
├── docs/                # Architecture globale, stratégie de sauvegarde/réplication et audit PingCastle
├── cloud-init/          # Modèles de provisionnement automatisé (anonymisés)
├── reseau-et-flux/      # Règles firewall, gestion des ports, DNS, proxy/reverse proxy et VPN
├── securite-iam/        # Configuration Keycloak, Teleport, Fail2ban et durcissement
└── supervision/         # Métrologie et tableaux de bord Zabbix & Grafana
