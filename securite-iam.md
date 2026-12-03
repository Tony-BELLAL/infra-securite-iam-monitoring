# Sécurité, IAM, Bastion & Durcissement

## 1. Gestion des Identités & Authentification (Active Directory + Keycloak)

La sécurisation de l'accès aux applications internes repose sur une gestion centralisée des identités et une authentification unifiée :

- **Active Directory (AD) :** Annuaire central des utilisateurs, groupes de sécurité, machines jointes au domaine et stratégies de groupe (GPO).
- **Keycloak (IAM / SSO) :**
    - Fédération avec l'annuaire Active Directory via LDAP/LDAPS afin de réutiliser les comptes existants sans duplication.
    - Mise en place du **SSO (Single Sign-On)** via OpenID Connect / SAML devant les applications web et portails internes.
    - Renforcement de l'authentification (MFA / politiques de sécurité) avant d'autoriser l'accès aux ressources applicatives.

---

## 2. Bastion d'Administration Privilégiée (Teleport)

Pour éviter d'exposer directement les ports d'administration (`SSH` / `RDP`) sur le réseau ou vers l'extérieur, l'accès aux machines virtuelles de la DMZ et du SI transite par **Teleport** :

- **Accès Zero-Trust :** Authentification centralisée avec délivrance de certificats éphémères à courte durée de vie, limitant le risque lié aux clés statiques.
- **Contrôle d'accès par rôle (RBAC) :** Chaque administrateur ou opérateur n'accède qu'aux hôtes et environnements correspondant à ses habilitations.
- **Audit & Traçabilité :** Enregistrement et journalisation des sessions d'administration (`SSH` / `RDP`) afin de pouvoir auditer les actions réalisées et faciliter l'investigation en cas d'incident.

---

## 3. Audit Active Directory avec PingCastle

Un audit de sécurité de l'annuaire **Active Directory** a été réalisé avec **PingCastle** afin d'identifier les faiblesses de configuration et d'établir un plan de remédiation concret :

1. **Analyse de l'existant :** Génération du rapport PingCastle pour évaluer les risques liés aux comptes privilégiés, aux délégations, aux trusts, aux politiques de mots de passe et aux protocoles anciens.
2. **Corrections & Durcissement :**
    - Séparation stricte des comptes privilégiés et des comptes standards, avec limitation des droits d'administration locale.
    - Désactivation ou restriction des protocoles obsolètes/vulnérables et renforcement des règles de sécurité via GPO.
    - Nettoyage des comptes obsolètes et contrôle des paramètres sensibles de l'annuaire.
3. **Vérification post-remédiation :** Nouvelle analyse pour vérifier la réduction des vulnérabilités identifiées.

---

## 4. Protection Active & Durcissement Système (Fail2ban)

En complément du filtrage réseau et de la fermeture des ports inutiles, le durcissement des hôtes s'appuie sur :

- **Fail2ban :** Analyse des journaux d'authentification et de services exposés pour détecter les tentatives répétées (force brute, scans anormaux) et appliquer un bannissement temporaire ou permanent des adresses IP fautives via le pare-feu.
- **Durcissement des accès distants :** Désactivation de la connexion directe `root` en SSH, privilège de l'authentification par clé/certificat plutôt que par mot de passe, et maintien des systèmes à jour.
