# Moorea Festival - Documents Légaux

Ce dépôt héberge les documents légaux de l'application mobile Moorea Festival sur GitHub Pages.

## 📄 Documents

- **Politique de Confidentialité** : `politique-confidentialite.html`
- **Conditions Générales d'Utilisation** : `cgu.html`

## 🚀 Déploiement sur GitHub Pages

### 1. Créer le dépôt sur GitHub

1. Créer un nouveau dépôt public sur GitHub nommé `moorea-privacy-policy`
2. Pousser les fichiers de ce dossier vers le dépôt

### 2. Activer GitHub Pages

1. Aller dans **Settings** → **Pages**
2. Sous **Source**, sélectionner la branche `main` (ou `master`)
3. Sélectionner le dossier `/ (root)`
4. Cliquer sur **Save**

### 3. URL GitHub Pages

Une fois activé, les pages seront accessibles à :
- **Page d'accueil** : `https://[votre-username].github.io/moorea-privacy-policy/`
- **Politique de confidentialité** : `https://[votre-username].github.io/moorea-privacy-policy/politique-confidentialite.html`
- **CGU** : `https://[votre-username].github.io/moorea-privacy-policy/cgu.html`

### 4. Utiliser un domaine personnalisé (optionnel)

Si vous souhaitez utiliser un domaine personnalisé (ex: `privacy.mooreafestival.fr`) :
1. Ajouter un fichier `CNAME` avec le nom de domaine
2. Configurer les enregistrements DNS chez votre hébergeur

## 📝 Mise à jour des URLs dans l'application

Après le déploiement, mettre à jour les URLs dans :
- `lib/features/menu/presentation/pages/ambassador_registration_page.dart`
- `docs/DEPLOYMENT.md`

## 🔒 Sécurité

- Les pages sont servies en HTTPS par GitHub Pages
- Aucune donnée personnelle n'est collectée sur ces pages
- Les pages sont statiques et ne nécessitent pas de backend

---

**Dernière mise à jour** : $(date)
