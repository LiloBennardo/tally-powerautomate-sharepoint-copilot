# Configuration des colonnes SharePoint

## Liste : `Candidatures_Formateurs`

Ce document détaille la configuration exacte de chaque colonne à créer dans la liste SharePoint.

---

## Colonnes à créer

### 1. `Civilite`
- **Type :** Choix
- **Options :** `Madame`, `Monsieur`
- **Valeur par défaut :** aucune

### 2. `Prenom`
- **Type :** Ligne de texte
- **Longueur max :** 255

### 3. `Nom`
- **Type :** Ligne de texte
- **Longueur max :** 255

### 4. `Email`
- **Type :** Ligne de texte
- **Longueur max :** 255

### 5. `Telephone`
- **Type :** Ligne de texte
- **Longueur max :** 255

### 6. `LieuResidence`
- **Type :** Ligne de texte
- **Longueur max :** 255

### 7. `PermisEuropeen`
- **Type :** Oui/Non
- **Valeur par défaut :** Non

### 8. `LinkedIn`
- **Type :** Ligne de texte
- **Longueur max :** 255

### 9. `SiteWeb`
- **Type :** Ligne de texte
- **Longueur max :** 255

### 10. `Langues`
- **Type :** Ligne de texte
- **Longueur max :** 255
- **Note :** Valeurs séparées par virgule (ex: `Français, Anglais`)

### 11. `CV_URL`
- **Type :** Plusieurs lignes de texte ⚠️
- **Note :** Doit être "Plusieurs lignes" car les URLs Tally dépassent 255 caractères

### 12. `Motivations`
- **Type :** Plusieurs lignes de texte

### 13. `DomainesFormation`
- **Type :** Ligne de texte
- **Longueur max :** 255
- **Note :** Valeurs séparées par virgule (ex: `Informatique, Marketing`)

### 14. `FormationsCatalogue`
- **Type :** Plusieurs lignes de texte

### 15. `FormationsNouvelles`
- **Type :** Plusieurs lignes de texte

### 16. `CommentEntenduParler`
- **Type :** Plusieurs lignes de texte

### 17. `DateCandidature`
- **Type :** Date et heure
- **Format :** Date et heure
- **Note :** Définie automatiquement par le flow via `utcNow()`

### 18. `Statut`
- **Type :** Choix
- **Options :** `Nouveau`, `En cours`, `Accepté`, `Refusé`
- **Valeur par défaut :** `Nouveau`

### 19. `TallyResponseId`
- **Type :** Ligne de texte
- **Longueur max :** 255
- **Note :** Clé de déduplication — ID unique de soumission Tally

---

## Notes importantes

- La colonne `Title` (système) est réutilisée pour stocker `Prénom + Nom`
- Ne pas supprimer la colonne `Title` — elle est obligatoire dans SharePoint
- L'ordre de création des colonnes n'a pas d'importance
- Après création, le flow Power Automate doit être rafraîchi pour détecter les nouvelles colonnes
