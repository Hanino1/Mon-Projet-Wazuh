# 🛡️ SOC Lab: Wazuh SIEM Deployment & Threat Detection

Ce dépôt contient la configuration et la documentation technique d'un **Security Operations Center (SOC)** local basé sur **Wazuh SIEM/XDR**, mis en place pour la détection de vulnérabilités, la surveillance d'intégrité et l'analyse d'attaques réseau.

---

## 🖥️ Architecture du Lab

| Composant | Système d'exploitation | Rôle & Modules |
| :--- | :--- | :--- |
| **Wazuh Manager** | Ubuntu Server | Centralisation des logs, corrélation des règles, Vulnerability Detector |
| **Wazuh Agent** | Windows | Endpoint surveillé, FIM (File Integrity Monitoring) |

---

## 🚀 Configurations & Fonctionnalités Clés

* **Sauvegarde de la Configuration (`ossec.conf`) :** Versioning et sauvegarde de la configuration système du serveur Wazuh.
* **Détection des Vulnérabilités :** Activation du module `<vulnerability-detection>` pour l'analyse continue des failles matérielles et logicielles (CVE) sur l'agent.
* **Surveillance d'Intégrité des Fichiers (FIM) :** Configuration du module `syscheck` en temps réel (`realtime="yes"`) sur le répertoire sensible `C:\Wazuh-Test`.
* **Détection d'Attaque Brute Force SSH :** Simulation d'une attaque automatisée par force brute et interdiction d'accès avec déclenchement d'alertes de sécurité sur le Dashboard :
  * **Rule 5760 :** `sshd: authentication failed.`
  * **Rule 2502 :** `syslog: User missed the password more than...` *(Alerte critique de niveau 10)*.

---

## 📂 Structure du Dépôt

```text
.
├── ossec.conf          # Fichier de configuration principal du Wazuh Manager
└── README.md           # Documentation et rapport technique du projet
