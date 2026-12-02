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
    class AD,KC,Zabbix lan;
```
