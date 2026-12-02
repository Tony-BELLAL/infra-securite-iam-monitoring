# Architecture Globale

Voici le schéma de l'infrastructure 

```mermaid
flowchart TD
    %% Zones externes
    User["Utilisateur / Admin Distant"]
    Internet("Cloud / Internet")

    %% Flux d'entrée principaux
    User -->|HTTPS| RP["Reverse Proxy (DMZ)"]
    User -->|Tunnel VPN| VPN_GW["Passerelle VPN"]

    %% Sous-réseau 1 : DMZ (10.10.30.0/24)
    subgraph DMZ ["Zone DMZ (10.10.30.0/24)"]
        RP --> Web["Serveur Web"]
        RP --> SSO_Ext["Keycloak (Auth)"]
        Proxy_Out["Proxy Sortant"]
    end

    %% Sous-réseau 2 : Administration (10.10.10.0/24)
    subgraph ADMIN ["Zone Administration (10.10.10.0/24)"]
        VPN_GW --> TP["Bastion Teleport"]
    end

    %% Sous-réseau 3 : Serveurs Internes (10.10.20.0/24)
    subgraph LAN ["Zone Serveurs Internes (10.10.20.0/24)"]
        AD["Active Directory & DNS"]
        KC["Keycloak (IAM / SSO)"]
        Zabbix["Zabbix & Grafana"]
    end

    %% Liaisons d'administration et de sécurité
    TP -.->|SSH / RDP Audité| DMZ
    TP -.->|SSH / RDP Audité| LAN
    RP --> SSO_Ext
    SSO_Ext -.-> KC
    Zabbix -.->|Collecte Métriques| DMZ
    Zabbix -.->|Collecte Métriques| LAN

    %% Liaison infrastructure commune
    DMZ --> AD
    LAN --> AD

    %% Style des nœuds
    classDef dmz fill:#f9f,stroke:#333,stroke-width:2px;
    classDef admin fill:#ff9,stroke:#333,stroke-width:2px;
    classDef lan fill:#bbf,stroke:#333,stroke-width:2px;

    class RP,Web,SSO_Ext dmz;
    class TP admin;
    class AD,KC,Zabbix lan;%%{init: {'flowchart': {'nodeSpacing': 45, 'rankSpacing': 65, 'curve': 'basis'}}}%%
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
