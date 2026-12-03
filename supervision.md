# Supervision, Observabilité & Alerting

## 1. Architecture de Supervision (Zabbix & Grafana)

La surveillance de l'infrastructure repose sur une architecture complémentaire combinant **Zabbix** (collecte des métriques, surveillance des services et déclenchement d'alertes) et **Grafana** (visualisation centralisée et tableaux de bord opérationnels).

- **Zabbix Server :** Collecte active et passive des données sur les machines virtuelles Linux et Windows Server réparties dans les différentes zones (DMZ, Administration, Cœur du SI), via `zabbix-agent2` et contrôles réseau/applicatifs.
- **Grafana :** Connexion directe à la source de données Zabbix afin de proposer des tableaux de bord clairs, synthétiques et lisibles pour suivre l'état global du SI et de chaque zone.

---

## 2. Périmètre Surveillé

| Catégorie | Éléments & Métriques suivis | Intérêt opérationnel |
| --- | --- | --- |
| **Ressources Systèmes** | Utilisation CPU, RAM, espace disque, I/O et charge système | Anticiper la saturation des VMs avant impact sur les applications |
| **Disponibilité Réseau & VMs** | Joignabilité ICMP/réseau, état des hôtes et services | Détecter rapidement un arrêt de VM, une coupure ou une latence anormale |
| **Services Critiques** | Active Directory, DNS, Keycloak, Teleport, Reverse Proxy, Serveur Web | S'assurer que l'authentification, la résolution de noms et l'accès aux apps fonctionnent |
| **Sécurité & Certificats** | Validité / expiration des certificats TLS, état de Fail2ban | Éviter les interruptions de service et vérifier la protection active |
| **Résilience & Sauvegardes** | Suivi des sauvegardes / réplications et espace de stockage dédié | Fiabiliser la reprise d'activité en cas d'incident |

---

## 3. Gestion des Alertes & Procédure d'Intervention

- **Hiérarchisation des alertes :** Définition de seuils pertinents (avertissement vs criticité élevée) afin de prioriser les incidents réels et éviter le bruit inutile.
- **Conduite à tenir en cas d'alerte :**
    1. Identifier l'alerte sur **Zabbix** et visualiser le contexte sur **Grafana**.
    2. Se connecter de manière sécurisée via le **VPN** et le bastion **Teleport** (session tracée).
    3. Diagnostiquer l'origine (ressource saturée, service arrêté, certificat, réseau) et appliquer la correction ou la restauration prévue.
