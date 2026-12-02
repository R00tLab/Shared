# R00tLab — Dépôt Partagé (`Shared`)

Bienvenue dans l'espace partagé du projet **R00tLab** : **Cyber War Room — Laboratoire d'Analyses Médicales**.
Ce dépôt sert de point d'ancrage commun entre la **Red Team**, la **Blue Team** et la **White Team / Game Master**, dans un environnement pédagogique isolé sur l'infrastructure de l'école (100 % fictif, sans exposition sur Internet).

---

## Liens et outils du projet

- **Suivi de projet & tickets (JIRA) :** `[À compléter — Insérer l'URL de votre espace JIRA R00tLab]`
- **Organisation GitHub :**
  - `RooLab-BlueTeam` *(accès restreint Blue Team & encadrant)* : portail médical, BDD, Docker/VM, SIEM, playbooks, correctifs.
  - `R00tLab-RedTeam` *(accès restreint Red Team & encadrant)* : faux portail des impôts (*quishing*), courrier QR code, scripts d'audit/exfiltration, rapport d'intrusion.
  - `Shared` *(ce dépôt — accessible à tous)* : cadrage, règles d'engagement, calendrier, main courante / décisions White Team, synthèses finales.

---

## Schéma d'architecture global

```text
+---------------------------------------------------------------------------------+
|                         INFRASTRUCTURE ÉCOLE (ISOLÉE)                         |
|                       Aucun accès direct depuis Internet                      |
+---------------------------------------------------------------------------------+

  [ RED TEAM — Poste Attaquant (Kali / Parrot) ]
        |
        |-- (1) Faux courrier impôts + QR code (Quishing)
        v
  [ Faux Site Impôts (Local / Pédagogique) ] ---> Collecte locale (Log / SQLite)
        |
        |-- (2) Réutilisation mot de passe -> Compte employé restreint (Secrétaire)
        v
  +-------------------------------------------------------------------------------+
  | Périmètre Cible — Laboratoire d'Analyses Médicales (VM / Docker Compose)    |
  |                                                                               |
  |   [ Reverse Proxy / WAF (ModSecurity en réaction) ]                            |
  |          |                                                                    |
  |          v                                                                    |
  |   [ Portail Web Médical ]  <--- (3) Trafic normal simulé (bruit de fond)     |
  |     - Espace Public                                                           |
  |     - Espace Patient (consultation / bilans PDF)                              |
  |     - Back-office Employé (RBAC : Secrétaire / Technicien-Biologiste / Admin) |
  |          |                                                                    |
  |          v                                                                    |
  |   [ Base de Données Relationnelle ]  (Isolée : accès restreint au serveur web)|
  |     - utilisateurs | patients (fictifs) | analyses | journaux_acces          |
  |                                                                               |
  |   [ Supervision & Logs ] ---> Collecte centralisée / SIEM (Wazuh, Loki, etc.)|
  +-------------------------------------------------------------------------------+
