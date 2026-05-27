<div align="center">

# Tally → Power Automate → SharePoint → Copilot Studio

### Pipeline d'automatisation no-code pour candidatures de formateurs

[![Tally](https://img.shields.io/badge/Tally-FFFFFF?style=for-the-badge&logo=tally&logoColor=black)](https://tally.so)
[![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)](https://make.powerautomate.com)
[![SharePoint](https://img.shields.io/badge/SharePoint-0078D4?style=for-the-badge&logo=microsoftsharepoint&logoColor=white)](https://www.microsoft.com/microsoft-365/sharepoint/collaboration)
[![Copilot Studio](https://img.shields.io/badge/Copilot_Studio-8E5EA8?style=for-the-badge&logo=githubcopilot&logoColor=white)](https://copilotstudio.microsoft.com)

[![Microsoft 365](https://img.shields.io/badge/Microsoft_365-D83B01?style=flat-square&logo=microsoft&logoColor=white)](https://www.microsoft.com/microsoft-365)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#-contribuer)

> Collecter, traiter et interroger des candidatures soumises via **Tally**, en utilisant des webhooks **Power Automate**, du stockage **SharePoint** et un agent IA **Copilot Studio** — le tout construit sur **Microsoft 365**.

</div>

---

## 📸 Aperçu

<div align="center">

![Vue d'ensemble de l'architecture du pipeline d'automatisation](docs/screenshots/architecture.png)

</div>

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A[📝 Tally — Formulaire candidat] -->|Webhook HTTP POST| B[⚡ Power Automate — Flow]
    B -->|Parsing JSON + mapping| C[(🗂️ SharePoint — Candidatures_Formateurs)]
    C -->|Source de connaissance| D[🤖 Copilot Studio — Agent IA]
    D -->|Réponses en langage naturel| E[👤 Utilisateur métier]
```

---

## 🛠️ Stack technique

| Couche | Outil | Rôle |
|:---|:---|:---|
| <img src="https://img.shields.io/badge/-Tally-FFFFFF?style=flat-square&logo=tally&logoColor=black" /> | **Tally.so** | Collecte des candidatures |
| <img src="https://img.shields.io/badge/-Power_Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white" /> | **Power Automate** | Réception webhook + écriture SharePoint |
| <img src="https://img.shields.io/badge/-SharePoint-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white" /> | **SharePoint Online** | Stockage structuré |
| <img src="https://img.shields.io/badge/-Copilot_Studio-8E5EA8?style=flat-square&logo=githubcopilot&logoColor=white" /> | **Copilot Studio** | Interrogation en langage naturel |
| <img src="https://img.shields.io/badge/-Microsoft_365-D83B01?style=flat-square&logo=microsoft&logoColor=white" /> | **Microsoft 365 Enterprise** | Environnement global |

---

## 📋 Champs du formulaire

<details>
<summary><b>Voir les 16 champs collectés</b></summary>

| Champ | Type | Obligatoire |
|:---|:---|:---:|
| Civilité | Choix unique (Madame/Monsieur) | ✅ |
| Prénom | Texte | ✅ |
| Nom | Texte | ✅ |
| Email | Email | ✅ |
| Téléphone | Téléphone | ✅ |
| Lieu de résidence | Texte | ✅ |
| Permis de travail européen | Oui/Non | ✅ |
| Profil LinkedIn | URL | ❌ |
| Site web | URL | ❌ |
| Langues de formation | Multi-select | ✅ |
| CV | Fichier | ✅ |
| Motivations | Texte long | ✅ |
| Domaines de formation | Multi-select | ✅ |
| Formations du catalogue | Texte long | ✅ |
| Formations nouvelles | Texte long | ✅ |
| Comment entendu parler | Multi-select | ❌ |

</details>

---

## ⚡ Flow Power Automate

<div align="center">

![Étapes du flow Power Automate : actions Message et création de l'élément SharePoint](docs/screenshots/power_automate_flow.png)

</div>

### Étapes du flow

```
1.  Trigger HTTP           → Reçoit le webhook Tally (POST JSON)
2.  Réponse HTTP 200       → Envoyée immédiatement pour éviter le timeout Tally (10s)
3.  Initialisation vars    → 16 variables de type Chaîne
4.  Appliquer à chacun     → Boucle sur le tableau data.fields
5.  Switch sur label       → 16 cases mappant chaque champ Tally vers une variable
6.  Message Langues        → Conversion UUID → texte (4 langues)
7.  Message Domaines 1     → Conversion UUID → nom de domaine (12 premiers domaines)
8.  Message Domaines 2     → Conversion UUID → nom de domaine (12 domaines restants)
9.  Message CV             → Troncature URL à 254 caractères (limite SharePoint)
10. Créer un élément SP    → Écriture dans la liste Candidatures_Formateurs
```

### 💡 Décisions techniques clés

| Décision | Raison |
|:---|:---|
| 🥇 Réponse HTTP placée en premier | Évite le timeout webhook Tally de 10 secondes |
| 🔄 Conversion UUID → texte via actions Message | Power Automate ne supporte pas map/filter nativement |
| ✂️ Domaines répartis sur 2 actions Message | Limite de longueur des expressions dans Power Automate |
| 📏 CV_URL en colonne « Plusieurs lignes de texte » | La colonne texte simple est limitée à 255 caractères |
| 🔑 TallyResponseId comme clé de déduplication | Empêche les doublons lors des retries du webhook |

---

## 🗂️ Structure de la liste SharePoint

**Liste :** `Candidatures_Formateurs`

<div align="center">

![Liste SharePoint Candidatures_Formateurs avec les candidatures reçues](docs/screenshots/sharepoint_list.png)

</div>

<details>
<summary><b>Voir le schéma complet des 20 colonnes</b></summary>

| Colonne | Type SP | Notes |
|:---|:---|:---|
| Title | Ligne de texte | = Prénom + Nom (généré automatiquement) |
| Civilite | Choix | Madame / Monsieur |
| Prenom | Ligne de texte | |
| Nom | Ligne de texte | |
| Email | Ligne de texte | |
| Telephone | Ligne de texte | |
| LieuResidence | Ligne de texte | |
| PermisEuropeen | Oui/Non | |
| LinkedIn | Ligne de texte | |
| SiteWeb | Ligne de texte | |
| Langues | Ligne de texte | Valeurs texte séparées par virgule |
| CV_URL | Plusieurs lignes | URL longue depuis le stockage Tally |
| Motivations | Plusieurs lignes | |
| DomainesFormation | Ligne de texte | Valeurs texte séparées par virgule |
| FormationsCatalogue | Plusieurs lignes | |
| FormationsNouvelles | Plusieurs lignes | |
| CommentEntenduParler | Plusieurs lignes | |
| DateCandidature | Date et heure | Définie automatiquement par le flow |
| Statut | Choix | Nouveau / En cours / Accepté / Refusé |
| TallyResponseId | Ligne de texte | ID unique de soumission Tally |

</details>

---

## 🤖 Agent Copilot Studio

<div align="center">

![Agent Copilot Studio connecté à la liste SharePoint comme source de connaissance](docs/screenshots/copilot_agent.png)

</div>

L'agent est connecté à la liste SharePoint comme source de connaissance et répond à des questions en langage naturel :

> 💬 *« Combien de candidats avons-nous ? »*
> 💬 *« Quels candidats parlent anglais ? »*
> 💬 *« Quels sont les domaines les plus représentés ? »*
> 💬 *« Résume les motivations des candidats en informatique »*
> 💬 *« Quelles nouvelles formations sont proposées ? »*
> 💬 *« Quels candidats ont un permis de travail européen valide ? »*

---

## 🚀 Guide d'installation

### Prérequis

- ✅ Tenant **Microsoft 365 Enterprise**
- ✅ Compte **Tally.so** avec accès aux intégrations
- ✅ Droits de création de sites **SharePoint**
- ✅ Licence **Power Automate** Standard
- ✅ Accès **Copilot Studio**

### 1️⃣ Cloner le repo

```bash
git clone https://github.com/LiloBennardo/tally-powerautomate-sharepoint-copilot.git
cd tally-powerautomate-sharepoint-copilot
```

### 2️⃣ Configurer les variables

```bash
cp config.example.json config.json
```

> ⚠️ **Ne jamais committer `config.json`** — il est listé dans `.gitignore`

### 3️⃣ SharePoint

1. Créer un site d'équipe
2. Créer une liste vide : `Candidatures_Formateurs`
3. Ajouter toutes les colonnes selon le tableau ci-dessus

### 4️⃣ Power Automate

1. Importer `flow/flow_schema.json` dans Power Automate
2. Reconnecter la connexion SharePoint avec vos identifiants
3. Mettre à jour l'URL du site et le nom de la liste dans l'action « Créer un élément »
4. Mettre à jour les mappings UUID dans les actions Message (voir `config.example.json`)
5. Enregistrer le flow → copier l'URL HTTP générée

> ⚠️ S'assurer de configurer :
> - Méthode : `POST`
> - Qui peut déclencher : `Tout le monde`

### 5️⃣ Tally

1. Ouvrir le formulaire → onglet `Integrations`
2. Ajouter un webhook
3. Coller l'URL Power Automate **complète** (avec les paramètres `sig`, `sp`, `sv`)
4. Activer le webhook

### 6️⃣ Copilot Studio

1. Créer un nouvel agent
2. Connecter la liste SharePoint comme source de connaissance
3. Configurer les topics selon les questions métier cibles

---

## 📁 Structure du repo

```
tally-powerautomate-sharepoint-copilot/
├── 📄 README.md
├── 🔒 .gitignore
├── ⚙️  config.example.json        # Template — copier vers config.json
├── 📂 flow/
│   └── flow_schema.json           # Export du flow Power Automate
└── 📂 docs/
    ├── sharepoint_columns.md      # Guide détaillé des colonnes
    └── 📂 screenshots/
        ├── architecture.png
        ├── power_automate_flow.png
        ├── sharepoint_list.png
        └── copilot_agent.png
```

---

## ⚠️ Points d'attention

> 🔁 L'URL webhook Power Automate change si le flow est recréé — **mettre à jour dans Tally à chaque fois**
>
> 🆔 Les UUIDs Tally des options multi-select sont **spécifiques au formulaire** — si le formulaire est modifié, mettre à jour les mappings UUID dans les actions Message
>
> 📏 La colonne `CV_URL` doit être de type **Plusieurs lignes de texte** (pas ligne simple) pour supporter les URLs longues
>
> 🔑 `TallyResponseId` sert de **clé de déduplication** pour éviter les doublons lors des retries webhook

---

<div align="center">

## 📄 Licence

[![MIT](https://img.shields.io/badge/Licence-MIT-green?style=for-the-badge)](LICENSE)

## 🤝 Contribuer

Les pull requests sont les bienvenues. Pour les changements majeurs, ouvrir une issue au préalable.

---

**Construit avec ❤️ pour la communauté Microsoft 365**

</div>
