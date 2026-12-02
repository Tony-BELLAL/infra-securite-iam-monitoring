# Documentation Générale — Architecture & Résilience

# 1. Vue d'ensemble de l'Infrastructure

L'objectif de ce projet est de **sécuriser l'accès aux applications internes et aux VMs du Système d'Information (SI)** via une segmentation réseau stricte, un contrôle d'accès centralisé (Reverse Proxy + Keycloak SSO) et un bastion d'administration audité (VPN + Teleport).

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 45, 'rankSpacing': 65, 'curve': 'basis'}}}%%
flowchart TB

    %% 1. UTILISATEURS & POSTES
    subgraph USERS["1. POSTES UTILISATEURS & ADMINISTRATEURS"]
        direction LR
        LocalUser["💻 Poste Interne (LAN)<br/>Accès Apps & SI"]
        RemoteUser["🌐 Poste Distant (Télétravail)<br/>Accès Apps & Admin"]
    end

    %% 2. FILTRAGE PÉRIMÉTRIQUE
    FW{"🔥 Pare-feu Périmétrique<br/>Filtrage strict & Fermeture ports"}

    LocalUser -->|Flux internes filtrés| FW
    RemoteUser -->|HTTPS : 443 / VPN| FW

    %% 3. ZONE DMZ (EXPOSITION CONTRÔLÉE)
    subgraph DMZ["2. ZONE DMZ — 10.10.30.0/24 (Exposition Contrôlée)"]
        direction LR
        RP["🛡️ Reverse Proxy<br/>Terminaison TLS & Routage"]
        F2B["🚫 Fail2ban<br/>Anti-bruteforce"]
        Web["🌍 Serveur Web<br/>Portail / Applications"]
        Proxy["🔁 Proxy Sortant<br/>Filtrage Web & MAJ"]
        F2B -.->|Bannissement IP| RP
        RP -->|Flux autorisés| Web
    end

    %% 4. ZONE ADMINISTRATION (ACCÈS SÉCURISÉ AUX VMs)
    subgraph ADMIN["3. ZONE ADMINISTRATION — 10.10.10.0/24 (Accès Privilégié SI)"]
        direction LR
        VPN["🔐 Passerelle VPN<br/>Pool 10.10.99.0/24"]
        TP["🏰 Bastion Teleport<br/>Accès SSH / RDP Audité"]
        VPN -->|Tunnel chiffré| TP
    end

    FW -->|HTTPS : 443| RP
    FW -->|Tunnel VPN| VPN

    %% 5. COEUR DU SI (APPLICATIONS INTERNES, VMs & IAM)
    subgraph SI["4. CŒUR DU SI — 10.10.20.0/24 (Applications, IAM & Supervision)"]
        direction LR
        KC["🔑 Keycloak (IAM / SSO)<br/>Contrôle d'accès Apps"]
        AD["🗂️ Active Directory & DNS<br/>Annuaire & Audit PingCastle"]
        Apps["⚙️ VMs & Applications<br/>Services Métiers du SI"]
        SUP["📊 Zabbix & Grafana<br/>Supervision & Alerting"]
    end

    %% LIAISONS VERS LE SI
    RP -.->|Authentification SSO| KC
    RP -->|Accès Apps protégées| Apps
    KC <-->|Fédération / LDAP| AD
    TP ==>|Admin SSH / RDP tracée| Apps
    TP ==>|Admin SSH / RDP tracée| DMZ
    SUP -.->|Collecte métriques| Apps
    SUP -.->|Collecte métriques| DMZ

    %% 6. SOCLE VIRTUALISATION & SAUVEGARDE / PRA
    subgraph INFRA["5. SOCLE VIRTUALISATION, AUTOMATISATION & RÉSILIENCE (PRA)"]
        direction LR
        Virt["🖥️ Cluster Virtualisation<br/>Templates & Cloud-Init"]
        Backup["💾 Sauvegardes Planifiées<br/>Stockage Isolé & Rétention"]
        Repl["🔄 Réplication & Redondance<br/>Continuité de Service (PRA)"]
        Virt -->|Snapshots / Backups| Backup
        Virt <-->|Réplication VMs| Repl
    end

    SI --- Virt

    %% STYLES CONTRASTÉS (LISIBLES EN MODE SOMBRE ET CLAIR)
    style USERS fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#f8fafc
    style DMZ fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style ADMIN fill:#1e293b,stroke:#f59e0b,stroke-width:2px,color:#f8fafc
    style SI fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#f8fafc
    style INFRA fill:#1e293b,stroke:#a855f7,stroke-width:2px,color:#f8fafc

    style LocalUser fill:#334155,stroke:#cbd5e1,stroke-width:1.5px,color:#ffffff
    style RemoteUser fill:#334155,stroke:#cbd5e1,stroke-width:1.5px,color:#ffffff
    style FW fill:#991b1b,stroke:#fecaca,stroke-width:2px,color:#ffffff

    style RP fill:#0284c7,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style F2B fill:#be123c,stroke:#ffe4e6,stroke-width:1.5px,color:#ffffff
    style Web fill:#0369a1,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style Proxy fill:#0369a1,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff

    style VPN fill:#b45309,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff
    style TP fill:#d97706,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff

    style KC fill:#059669,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style AD fill:#047857,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style Apps fill:#065f46,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style SUP fill:#0f766e,stroke:#ccfbf1,stroke-width:1.5px,color:#ffffff

    style Virt fill:#6d28d9,stroke:#ede9fe,stroke-width:1.5px,color:#ffffff
    style Backup fill:#7e22ce,stroke:#f3e8ff,stroke-width:1.5px,color:#ffffff
    style Repl fill:#581c87,stroke:#f3e8ff,stroke-width:1.5px,color:#ffffff
```

# 2. Segmentation & Plan d'Adressage

| **Zone** | **Sous-réseau** | **Rôle & Services hébergés** |
| --- | --- | --- |
| ADMIN | 10.10.10.0/24 | Bastion Teleport, rebond d'administration sécurisé |
| SERVEURS (SI) | 10.10.20.0/24 | Active Directory, DNS, Keycloak, VMs Applications, Zabbix, Grafana |
| DMZ | 10.10.30.0/24 | Reverse Proxy, Serveur Web, Proxy, Fail2ban |
| VPN | 10.10.99.0/24 | Pool d'adresses attribuées aux clients distants authentifiés |

# 3. Choix d'Architecture & Justification

**Sécurisation de l'accès aux applications internes & VMs :**

Aucune machine interne n'est exposée directement sur Internet. Les flux applicatifs passent par le Reverse Proxy avec authentification Keycloak (SSO), et les accès d'administration transitent par le VPN puis le bastion Teleport.

**Isolation & Durcissement :**

Segmentation réseau par zones, filtrage strict au pare-feu, fermeture des ports non nécessaires et bannissement automatique via Fail2ban.

**Standardisation :**

Provisionnement automatisé des machines virtuelles via templates et Cloud-Init.

**Observabilité :**

Supervision centralisée des hôtes et services avec Zabbix et tableaux de bord Grafana.

# 4. Sauvegarde, Réplication & Continuité d'Activité (PRA)

**Redondance & Réplication :**

Réplication des machines virtuelles critiques et des composants essentiels (annuaire AD/DNS/pare-feu) pour éviter tout point de défaillance unique.

**Sauvegardes planifiées :**

Sauvegardes régulières vers un stockage dédié isolé avec politique de rétention glissante (quotidienne / hebdomadaire).

**Tests de restauration :**

Validation périodique de l'intégrité des sauvegardes afin de garantir la reprise d'activité en cas d'incident.
