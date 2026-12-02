# Document de Cadrage — Cyber War Room « Laboratoire d'Analyses Médicales »

## 1. Contexte et scénario global

Ce projet est une **Cyber War Room** pédagogique opposant deux équipes autour d'une cible réaliste : un **laboratoire d'analyses médicales**.

* **Blue Team (Défense) :** Équipe informatique du laboratoire chargée de concevoir, déployer, superviser et défendre le portail web ainsi que la base de données des dossiers patients.
* **Red Team (Attaque) :** Groupe cybercriminel cherchant à compromettre le système pour **exfiltrer les données médicales des patients** (exclusivement fictives) dans le but simulé de les revendre.

### Vecteur d'accès initial (*Quishing*)
1. La Red Team réalise un **hameçonnage physique** : un faux courrier postal se faisant passer pour les impôts, intégrant un QR code.
2. Le QR code renvoie vers un **faux site de collecte d'identifiants** (hébergé localement et conçu par la Red Team, avec mention pédagogique discrète).
3. **Hypothèse actée pour le lancement :** On part du principe qu'un employé du laboratoire s'est forcément fait piéger. En testant ses identifiants, les attaquants constatent qu'il a **réutilisé le même mot de passe** pour son accès professionnel.
4. **Point de départ technique :** La Red Team démarre la simulation avec les identifiants valides d'un employé à **privilèges restreints** (ex. secrétaire d'accueil). Ce compte ne donne pas accès directement à l'intégralité des dossiers médicaux : les attaquants doivent exploiter des faiblesses applicatives ou de configuration pour progresser vers la base de données.

### Paramètres du projet
* **Durée :** 8 séances d'environ 7 heures (~56 heures au total), réparties entre **décembre et mai**.
* **Participants :** Équipe mixte **B1, B3, M1 et M2 cybersécurité**, incluant plusieurs membres ayant un bagage en développement.
* **Périmètre technique :** Volontairement centré sur le **serveur web et la base de données** (pas d'Active Directory ni de réseau interne complet) afin de garantir un projet maîtrisé et jouable dans les délais.
* **Hébergement :** Infrastructure de l'école (environnement strictement isolé, sans exposition sur Internet).

---

## 2. Besoins fonctionnels, techniques et opérationnels

### Besoins fonctionnels (Portail Web du laboratoire)
* **Espace public :** Présentation du laboratoire, horaires, informations pratiques.
* **Espace patient :** Connexion dédiée permettant à un patient de consulter et télécharger ses propres résultats d'analyses (fiches web ou PDF).
* **Espace employé (Back-office) :** Interface authentifiée avec gestion de rôles (RBAC) :
  * *Secrétaire d'accueil (compte victime) :* Gestion basique des rendez-vous et fiches administratives, sans accès massif aux bilans ni export global.
  * *Technicien / Biologiste :* Saisie et consultation des résultats d'analyses.
  * *Administrateur :* Gestion des comptes, des rôles et des exports.

### Base de données (BDD)
* **Tables minimales :**
  * `utilisateurs` (employés, rôles, mots de passe hachés)
  * `patients` (identité, numéro de sécurité sociale fictif, coordonnées)
  * `analyses` (type d'examen, résultats, date, lien vers le patient, référence PDF)
  * `journaux_acces` (logs applicatifs des actions sensibles)
* **Volume de données :** Quelques centaines de dossiers patients **100 % fictifs** (générés par script, ex. `Faker`) pour simuler une cible d'exfiltration crédible.

### Exigences d'infrastructure et d'exploitation
* **Cloisonnement & Snapshots :** Déploiement conteneurisé (Docker Compose) ou en VM isolées sur l'infra école, avec sauvegarde propre (*snapshot* + dump BDD) avant le lancement de la War Room.
* **Journalisation (Logging) :** Collecte centralisée des logs serveur web, applicatifs et base de données pour permettre la détection.
* **Bruit de fond (Trafic normal) :** Script léger simulant des visites et connexions patients légitimes pendant la War Room afin que le trafic de la Red Team ne soit pas immédiatement visible par simple absence d'autres utilisateurs.
* **Contrainte de disponibilité (SLA) :** La Blue Team ne peut pas couper le site ni bloquer tous les comptes employés en cas d'alerte ; elle doit corriger chirurgicalement tout en maintenant le service disponible.
* **Règles d'engagement (RoE) :** Interdiction de détruire l'infrastructure (pas de chiffrement destructif sans sauvegarde, pas de DDoS saturant l'infra école).

### Conditions de victoire
* **Red Team :** Exfiltrer un volume défini de dossiers patients fictifs (ou un fichier/flag cible) et documenter l'intégralité de la chaîne d'attaque.
* **Blue Team :** Identifier le compte employé compromis, le neutraliser, comprendre le chemin d'attaque, corriger la ou les failles et préserver la disponibilité du portail.

---

## 3. Organisation GitHub (Dépôt privé unique)

Le projet repose sur **un seul dépôt GitHub privé** structuré en deux dossiers principaux (`/blue-team` et `/red-team`), avec un **engagement sur l'honneur** de chaque équipe de ne pas consulter le travail de l'équipe adverse avant la séance finale.

### Bonnes pratiques pour éviter les spoils accidentels
* **Deux branches principales isolées :** `blue-main` (dossier `/blue-team`) et `red-main` (dossier `/red-team`). Aucune fusion sur `main` avant la séance 8.
* **Notifications filtrées :** Chaque membre règle le dépôt sur *« Participating and @mentions »* (et non *« All Activity »*).
* **Commits neutres :** Utiliser des messages génériques (ex. `update backoffice`) qui ne révèlent pas une faille ou un outil spécifique dans le fil d'activité.
* **Secrets hors Git :** Ne jamais commiter les mots de passe réels, clés secrètes ou fichiers `.env` utilisés le jour J (`.env` dans `.gitignore`, uniquement un `.env.example` versionné).

---

## 4. Aide au choix des langages et technologies

Le principe directeur est de **choisir la stack déjà maîtrisée par les développeurs de la Blue Team**, afin de consacrer l'essentiel du temps à la sécurité et au scénario plutôt qu'à l'apprentissage d'un framework complexe.

### A. Développement Web (Portail du laboratoire)

| Option | Stack proposée | Profil d'équipe adapté | Atouts & vigilance cyber |
| :--- | :--- | :--- | :--- |
| **Option A (Recommandée)** | **Python (Flask ou FastAPI)** + HTML/CSS/Bootstrap | Profils cyber/scripting, facile à lire pour les B1/B3 | Prototypage très rapide ; contrôle précis des failles ou protections ; génération simple des fausses données (`Faker`). *(Django est aussi possible mais protège nativement contre beaucoup de failles par défaut).* |
| **Option B** | **PHP 8** (natif structuré ou Slim / Laravel) + HTML/CSS/JS | Profils dev web classiques / BTS | Très représentatif des laboratoires réels ; déploiement simple ; surface d'attaque web classique (upload, sessions, SQLi, IDOR). |
| **Option C** | **Node.js (Express)** + React ou Vue.js | Développeurs déjà à l'aise en JS/TS | Architecture API REST moderne ; terrain idéal pour travailler sur le contrôle d'accès API, JWT et CORS. |
| **Option D (À éviter sauf forte maîtrise)** | **C# (.NET)** ou **Java (Spring Boot)** | Profils dev entreprise / logiciels lourds | Réaliste en milieu hospitalier mais plus long à mettre en place au vu du délai. |

### B. Base de données
* **Recommandé : PostgreSQL** ou **MySQL / MariaDB** — Standard réaliste pour des données médicales relationnelles et compatible avec tous les outils d'audit SQL.
* **Alternative légère : SQLite** — Uniquement si contrainte de temps extrême (pas de serveur BDD dédié à superviser).
* **Spécifique : MongoDB** — Uniquement si la stack est 100 % JS et que le NoSQL est déjà maîtrisé.

### C. Scripting et faux portail de *Quishing*
* **Scripting (deux équipes) :** **Python** (peuplement BDD, simulation de trafic, automatisation d'audit/exfiltration) et **Bash / PowerShell** (admin serveur, analyse de logs).
* **Faux site des impôts (Red Team) :** Page statique HTML/CSS crédible (avec mention discrète *« Exercice pédagogique »*) + mini back-end **Python (Flask)** ou **PHP** enregistrant les saisies en local (log ou SQLite) + script Python (`qrcode`) pour générer le QR code intégré au courrier PDF.

---

## 5. Boîte à outils par équipe

### Blue Team (Défense & Construction)
* **Infrastructure & Déploiement :** Docker & Docker Compose, VM école (Proxmox / VMware / VirtualBox), snapshots.
* **Serveur Web & Protection :** Nginx ou Apache, Fail2ban, ModSecurity (WAF — à conserver comme outil de réaction).
* **Réseau & Pare-feu :** UFW / iptables ou pfSense / OPNsense (isoler la BDD pour qu'elle ne réponde qu'au serveur web).
* **Supervision & Détection (SIEM) :** **Wazuh** (tout-en-un) ou **Grafana + Loki** (léger) ou Stack ELK.
* **Analyse réseau & Forensique :** Wireshark, `tcpdump`.
* **Gestion de crise :** TheHive ou main courante partagée (Markdown / Wiki local).

### Red Team (Attaque & Quishing)
* **Postes d'attaque :** Kali Linux ou Parrot OS.
* **Quishing :** GoPhish (optionnel), bibliothèque Python `qrcode`, générateur PDF/mise en page courrier.
* **Reconnaissance & Cartographie :** Nmap, Gobuster / Feroxbuster / ffuf, Wappalyzer.
* **Audit & Exploitation Web :** Burp Suite Community, OWASP ZAP, SQLmap.
* **Post-exploitation & Exfiltration :** LinPEAS / WinPEAS, Netcat, Chisel, scripts Python personnalisés.
* **Documentation & Preuves :** Obsidian, CherryTree ou SysReptor.

---

## 6. Organisation et répartition des rôles (« Qui fait quoi ? »)

La répartition s'appuie directement sur les **spécialités de chaque profil** (développement applicatif vs cybersécurité opérationnelle), avec des responsabilités distinctes pour chaque groupe.

### Blue Team (Défense & Construction)

| Profil | Rôle dans le projet | Phase de construction (Séances 1 à 5) | Phase War Room (Séances 6 à 7) |
| :--- | :--- | :--- | :--- |
| **M1 (Profil Dev)** | **Architecte Applicatif & Lead Dev** | Choix de la stack, architecture globale (back-end, API, gestion de sessions), conception du schéma SQL et supervision technique du code. | Diagnostic rapide dans le code source lors d'une alerte, validation et déploiement des correctifs à chaud (*hotfix*), garant de la disponibilité applicative (SLA). |
| **B3 (Profil Dev)** | **Développeurs Web & Outillage** | Développement des interfaces (Public, Patient, Employé), génération des bilans PDF, script de peuplement (`Faker`) et script de simulation de trafic légitime (bruit de fond). | Développement des correctifs avec le M1, ajout rapide de logs applicatifs ciblés pour aider les analystes, correction des contrôles d'accès ou requêtes SQL. |
| **B3 (Profil Cyber)** | **Responsables SecOps, Infra & Défense** | Déploiement sur l'infra école (Docker/VM), configuration réseau/Nginx/pare-feu, mise en place du SIEM et de la centralisation des logs, rédaction des playbooks de crise et snapshots. | Pilotage de la cellule de crise (SOC Lead), corrélation d'alertes, confinement (blocage IP, révocation de sessions/comptes), analyse réseau/forensique et durcissement en direct. |
| **B1 (Profil Cyber)** | **Recette, Support Infra & Analystes SOC N1** | Tests fonctionnels du portail, documentation d'installation/exploitation, assistance à la configuration des agents de logs et vérification des remontées SIEM. | Surveillance continue des tableaux de bord et des logs d'accès, remontée des anomalies aux B3 cyber, tenue de la main courante horodatée des incidents. |

### Red Team (Attaque & Quishing)

| Profil | Rôle dans le projet | Phase de préparation (Séances 1 à 5) | Phase War Room (Séances 6 à 7) |
| :--- | :--- | :--- | :--- |
| **M2 (Profil Cyber)** | **Red Team Lead & Exploitation avancée** | Stratégie globale d'intrusion (cartographie MITRE ATT&CK), validation des règles d'engagement, préparation des scénarios d'élévation de privilèges et d'exfiltration. | Coordination de l'équipe, exploitation des failles complexes, arbitrage furtivité/vitesse, pivot vers la base de données et validation technique des preuves. |
| **B3 (Profil Cyber)** | **Pentesters Web & Audit** | Préparation de l'environnement d'audit (Kali, Burp Suite, ffuf, SQLmap), checklists OWASP et méthodologie de tests sur le back-office. | Audit actif depuis le compte employé compromis (contrôle d'accès, injections, manipulation de sessions/tokens), identification des vecteurs d'escalade. |
| **B3 (Profil Dev)** | **Développeurs Quishing & Tooling Offensif** | Développement complet du faux site des impôts (front-end réaliste + back-end de capture locale + génération dynamique du QR code) et préparation de scripts d'automatisation Python. | Lecture/analyse du code côté client (JS), écriture de scripts sur mesure pour exploiter une faille discrètement (ex. extraction lente et espacée pour contourner la détection SIEM) et automatiser l'exfiltration. |
| **B1 (Profil Cyber)** | **Quishing (Courrier), Recon & Reporting** | Conception du faux courrier postal des impôts, veille/scénarisation OSINT fictive, préparation du modèle de rapport d'intrusion. | Cartographie des pages et endpoints accessibles, collecte systématique des captures d'écran horodatées et rédaction en continu du rapport d'intrusion. |

### Arbitrage et équilibrage (White Team)
Les profils M1, M2 et B3 étant répartis dans les deux équipes, le rôle d'arbitre neutre (validation des règles d'engagement et audit rapide en séance 5) est idéalement confié à un **encadrant / intervenant pédagogique**.

---

## 7. Équilibrage : un site « réaliste mais attaquable »

Pour éviter un site soit trop verrouillé (Red Team bloquée), soit artificiellement vulnérable (Blue Team connaissant déjà les failles) :

1. **Viser un niveau « PME réaliste » en V1 :**
   * Pas de MFA sur l'espace employé au coup d'envoi (rendant crédible la réutilisation du mot de passe volé).
   * Pas de WAF strict (ModSecurity) activé dès la minute 0 : garder ces mesures comme **leviers de réaction** pendant les séances 6 et 7.
   * Interdiction pour la Blue Team de scanner son propre site avec des outils automatisés avant la séance 6.
2. **Audit et calibrage par le Game Master (Séance 5) :**
   * Une fois la V1 figée, le Game Master audite le site en privé.
   * Si l'application est trop solide, il introduit discrètement **2 à 3 faiblesses réalistes** sans informer la Blue Team ni indiquer leur emplacement à la Red Team.

### Exemples de surfaces d'attaque crédibles (OWASP)
* **IDOR / BOLA sur les bilans PDF :** URL séquentielle (`/bilan/1042.pdf`) vérifiant la connexion mais pas les droits d'accès au dossier spécifique.
* **Injection SQL ou fuite de données API :** Filtre de recherche patients mal paramétré ou endpoint renvoyant des champs non filtrés.
* **Élévation de privilèges verticale :** Boutons admin masqués uniquement en front-end sans vérification stricte du rôle côté serveur (ex. `/admin/export-patients`).
* **Mauvaise hygiène de configuration :** Fichier de sauvegarde accessible, compte BDD trop privilégié ou mode debug laissé actif.

---

## 8. Feuille de route prévisionnelle (8 séances × 7h)

| Séance | Période | Objectifs clés |
| :--- | :--- | :--- |
| **Séance 3** | 2 décembre | **Cadrage & Socle :** Choix définitif de la stack, mise en place du dépôt Git (`blue-main` / `red-main`), maquettes + schéma BDD (Blue), scénario *quishing* + RoE + début courrier/faux site (Red). |
| **Séance 4** | 6 janvier | **Développement cœur :** Auth + 3 espaces + peuplement `Faker` (Blue) ; faux site impôts fonctionnel + courrier QR code + préparation VM Kali/Burp (Red). |
| **Séance 5** | 7 janvier | **Finalisation fonctionnelle :** Bilans PDF, gestion des rôles, intégration Nginx (Blue) ; tests complets de la chaîne *quishing* + checklists OWASP (Red). |
| **Séance 6** | 27 janvier | **Logging & Gel V1 :** Centralisation des logs/SIEM, alertes clés, **snapshot propre** + création du compte secrétaire victime (Blue) ; validation connectivité réseau cible et répartition des postes (Red). |
| **Séance 7** | 10 mars | **Recette & Calibrage :** Tests de bout en bout, script de trafic normal, audit privé et ajustement de la difficulté par le Game Master. |
| **Séance 8** | 31 mars | **War Room — Acte 1 (Intrusion & Détection) :** Démonstration rapide du *quishing*, connexion avec le compte compromis, reconnaissance et tentatives d'élévation vs supervision temps réel et enquête Blue Team. |
| **Séance 9** | 21 avril | **War Room — Acte 2 (Remédiation & Escalade) :** Correctifs à chaud, durcissement, maintien de la disponibilité vs contournement et finalisation de l'exfiltration. Gel des preuves en fin de séance. |
| **Séance 10** | 12 mai | **Débriefing Purple Team & Rendu :** Croisement des chronologies attaque/défense, fusion de `blue-main` et `red-main` sur `main`, rapport post-mortem et préparation de la soutenance. |
