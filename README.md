# Tally → Power Automate → SharePoint → Copilot Studio

> Pipeline d'automatisation pour collecter, traiter et interroger des candidatures soumises via Tally, en utilisant des webhooks Power Automate, SharePoint et Copilot Studio — construit sur Microsoft 365.

---

## 📸 Captures d'écran

![Vue d'ensemble de l'architecture du pipeline d'automatisation](docs/screenshots/architecture.png)

---

## 🏗️ Architecture

```
Tally (formulaire)
    │  Webhook HTTP POST
    ▼
Power Automate (flow)
    │  Parsing JSON + mapping des champs
    ▼
Liste SharePoint : Candidatures_Formateurs
    │  Source de connaissance
    ▼
Copilot Studio (agent IA)
```

---

## 🛠️ Stack technique

| Couche | Outil | Rôle |
|---|---|---|
| Formulaire | Tally.so | Collecte des candidatures |
| Automatisation | Power Automate | Réception webhook + écriture SharePoint |
| Base de données | SharePoint Online | Stockage structuré |
| Agent IA | Copilot Studio | Interrogation en langage naturel |
| Infrastructure | Microsoft 365 Enterprise | Environnement global |

---

## 📋 Champs du formulaire

| Champ | Type | Obligatoire |
|---|---|---|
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

---

## ⚙️ Flow Power Automate

![Étapes du flow Power Automate : actions Message et création de l'élément SharePoint](docs/screenshots/power_automate_flow.png)

### Étapes du flow

```
1. Trigger HTTP           → Reçoit le webhook Tally (POST JSON)
2. Réponse HTTP 200       → Envoyée immédiatement pour éviter le timeout Tally (10s)
3. Initialisation vars    → 16 variables de type Chaîne
4. Appliquer à chacun     → Boucle sur le tableau data.fields
5. Switch sur label       → 16 cases mappant chaque champ Tally vers une variable
6. Message Langues        → Conversion UUID → texte (4 langues)
7. Message Domaines 1     → Conversion UUID → nom de domaine (12 premiers domaines)
8. Message Domaines 2     → Conversion UUID → nom de domaine (12 domaines restants)
9. Message CV             → Troncature URL à 254 caractères (limite SharePoint)
10. Créer un élément SP   → Écriture dans la liste Candidatures_Formateurs
```

### Décisions techniques clés

| Décision | Raison |
|---|---|
| Réponse HTTP placée en premier | Évite le timeout webhook Tally de 10 secondes |
| Conversion UUID → texte via actions Message | Power Automate ne supporte pas map/filter nativement |
| Domaines répartis sur 2 actions Message | Limite de longueur des expressions dans Power Automate |
| CV_URL en colonne "Plusieurs lignes de texte" | La colonne texte simple est limitée à 255 caractères |
| TallyResponseId comme clé de déduplication | Empêche les doublons lors des retries du webhook |

---

## 🗂️ Structure de la liste SharePoint

**Liste :** `Candidatures_Formateurs`

![Liste SharePoint Candidatures_Formateurs avec les candidatures reçues](docs/screenshots/sharepoint_list.png)

| Colonne | Type SP | Notes |
|---|---|---|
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

---

## 🤖 Agent Copilot Studio

![Agent Copilot Studio connecté à la liste SharePoint comme source de connaissance](docs/screenshots/copilot_agent.png)

L'agent est connecté à la liste SharePoint comme source de connaissance et répond à des questions telles que :

- *"Combien de candidats avons-nous ?"*
- *"Quels candidats parlent anglais ?"*
- *"Quels sont les domaines les plus représentés ?"*
- *"Résume les motivations des candidats en informatique"*
- *"Quelles nouvelles formations sont proposées ?"*
- *"Quels candidats ont un permis de travail européen valide ?"*

---

## 🚀 Guide d'installation

### Prérequis

- Tenant Microsoft 365 Enterprise
- Compte Tally.so avec accès aux intégrations
- Droits de création de sites SharePoint
- Licence Power Automate Standard
- Accès Copilot Studio

### 1. Cloner le repo

```bash
git clone https://github.com/VOTRE_USERNAME/tally-powerautomate-sharepoint-copilot.git
```

### 2. Configurer les variables

Copier `config.example.json` vers `config.json` et renseigner vos valeurs :

```bash
cp config.example.json config.json
```

> ⚠️ Ne jamais committer `config.json` — il est listé dans `.gitignore`

### 3. SharePoint

1. Créer un site d'équipe
2. Créer une liste vide : `Candidatures_Formateurs`
3. Ajouter toutes les colonnes selon le tableau ci-dessus

### 4. Power Automate

1. Importer `flow/flow_schema.json` dans Power Automate
2. Reconnecter la connexion SharePoint avec vos identifiants
3. Mettre à jour l'URL du site et le nom de la liste dans l'action "Créer un élément"
4. Mettre à jour les mappings UUID dans les actions Message (voir `config.example.json`)
5. Enregistrer le flow → copier l'URL HTTP générée

> ⚠️ S'assurer de configurer :
> - Méthode : `POST`
> - Qui peut déclencher : `Tout le monde`

### 5. Tally

1. Ouvrir le formulaire → onglet `Integrations`
2. Ajouter un webhook
3. Coller l'URL Power Automate **complète** (avec les paramètres `sig`, `sp`, `sv`)
4. Activer le webhook

### 6. Copilot Studio

1. Créer un nouvel agent
2. Connecter la liste SharePoint comme source de connaissance
3. Configurer les topics selon les questions métier cibles

---

## 📁 Structure du repo

```
tally-powerautomate-sharepoint-copilot/
├── README.md
├── config.example.json        # Template — copier vers config.json et renseigner
├── .gitignore
├── flow/
│   └── flow_schema.json       # Export du flow Power Automate (format Logic Apps)
└── docs/
    ├── sharepoint_columns.md  # Guide détaillé de configuration des colonnes
    └── screenshots/
        ├── architecture.png
        ├── power_automate_flow.png
        ├── sharepoint_list.png
        └── copilot_agent.png
```

---

## ⚠️ Points d'attention

- L'URL webhook Power Automate change si le flow est recréé — mettre à jour dans Tally à chaque fois
- Les UUIDs Tally des options multi-select sont spécifiques au formulaire — si le formulaire est modifié, mettre à jour les mappings UUID dans les actions Message
- La colonne `CV_URL` doit être de type **Plusieurs lignes de texte** (pas ligne simple) pour supporter les URLs longues
- `TallyResponseId` sert de clé de déduplication pour éviter les doublons lors des retries webhook

---

## 📄 Licence

MIT

---

## 🤝 Contribuer

Les pull requests sont les bienvenues. Pour les changements majeurs, ouvrir une issue au préalable.
