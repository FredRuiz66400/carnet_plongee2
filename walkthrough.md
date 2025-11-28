# Carnet de Plongée Numérique - Walkthrough

## Vue d'ensemble

Application web progressive de gestion de carnet de plongée permettant aux plongeurs d'enregistrer, suivre et analyser leurs plongées sous-marines.

## Fonctionnalités implémentées

### 🏠 Tableau de bord (Dashboard)

Le tableau de bord offre une vue d'ensemble complète de l'activité de plongée :

- **Statistiques en temps réel** : Affichage de 4 cartes statistiques principales
  - Total des plongées effectuées
  - Temps total passé sous l'eau
  - Profondeur maximale atteinte
  - Profondeur moyenne
- **Plongées récentes** : Liste des dernières plongées enregistrées avec détails complets
- **Conseil du jour** : Section informative avec des rappels de sécurité

### ➕ Ajout de plongée

Formulaire complet pour enregistrer une nouvelle plongée avec les champs suivants :

**Informations générales :**

- Date et heure de la plongée
- Lieu (ville, pays)
- Site de plongée spécifique

**Données techniques :**

- Profondeur maximale (en mètres)
- Durée de la plongée (en minutes)
- Température de l'eau (en °C)
- Visibilité (en mètres)

**Conditions et équipement :**

- Conditions de plongée (Excellentes, Bonnes, Moyennes, Difficiles)
- Nom du binôme
- Pression d'air au début (en bar)
- Pression d'air à la fin (en bar)

**Notes :**

- Zone de texte libre pour observations, faune observée, conditions particulières

### 📖 Liste des plongées

Vue complète de toutes les plongées enregistrées avec :

- **Recherche avancée** : Barre de recherche pour filtrer par site, lieu ou notes
- **Filtres et tri** : Options de tri par date, profondeur ou durée
- **Cartes de plongée** : Chaque plongée affichée dans une carte détaillée comprenant :
  - Titre et localisation
  - Date de la plongée
  - Statistiques principales (profondeur, durée, température, visibilité)
  - Badge de conditions
  - Notes et observations
  - Nom du binôme
  - Bouton de suppression

### 📊 Statistiques

Page d'analyse détaillée avec :

**Statistiques globales :**

- Total des plongées
- Temps total cumulé
- Profondeur maximale
- Profondeur moyenne
- Température moyenne de l'eau
- Visibilité moyenne

**Répartition par profondeur :**

- Graphique en barres montrant la distribution des plongées par tranche de profondeur
- Pourcentages calculés automatiquement

**Records personnels :**

- Plongée la plus profonde
- Plongée la plus longue
- Meilleure visibilité

### ⚙️ Réglages

Section de configuration de l'application :

**Profil utilisateur :**

- Nom d'utilisateur personnalisable
- Niveau de certification (Débutant, Open Water, Advanced Open Water, Rescue Diver, Divemaster, Instructeur)

**Préférences :**

- Choix des unités de mesure (Métrique/Impérial)

**Gestion des données :**

- Export des données au format JSON
- Import de données depuis un fichier JSON
- Sauvegarde locale via localStorage

## Architecture technique

### Structure des fichiers

```
carnet_de_plongee/
├── index.html          # Structure HTML de l'application
├── styles.css          # Styles et design de l'interface
├── script.js           # Logique JavaScript et gestion des données
└── walkthrough.md      # Documentation (ce fichier)
```

### Technologies utilisées

- **HTML5** : Structure sémantique de l'application
- **CSS3** : Design moderne avec glassmorphisme, gradients et animations
- **JavaScript (Vanilla)** : Logique applicative sans framework
- **Font Awesome 6.0** : Bibliothèque d'icônes
- **localStorage** : Persistance des données côté client

### Design et UX

**Palette de couleurs :**

- Dégradé principal : Bleu marine (#0f172a) → Bleu (#1e40af) → Émeraude (#059669)
- Accents : Cyan (#06b6d4), Teal (#14b8a6), Orange (#f97316), Purple (#8b5cf6)

**Effets visuels :**

- Glassmorphisme avec `backdrop-filter: blur()`
- Bordures translucides
- Animations de transition fluides
- Effets de survol interactifs
- Design responsive optimisé pour mobile (max-width: 428px)

**Navigation :**

- Barre de navigation fixe en bas de l'écran
- 5 sections principales accessibles en un clic
- Indicateur visuel de la section active

## Stockage des données

Les données sont stockées localement dans le navigateur via `localStorage` :

```javascript
// Structure d'une plongée
{
  id: "timestamp_unique",
  date: "2024-01-15",
  time: "09:00",
  location: "Marseille, France",
  site: "Épave du Donator",
  maxDepth: 25,
  duration: 45,
  waterTemp: 18,
  visibility: 15,
  conditions: "Bonnes",
  buddyName: "Jean Dupont",
  airStart: 200,
  airEnd: 50,
  notes: "Belle plongée, nombreux poissons observés"
}
```

## Fonctionnalités de calcul

L'application calcule automatiquement :

- **Statistiques globales** : Sommes, moyennes et maximums
- **Répartition par profondeur** : Distribution en 4 tranches (0-10m, 10-20m, 20-30m, 30m+)
- **Records personnels** : Valeurs maximales pour chaque métrique
- **Mise à jour en temps réel** : Toutes les statistiques se mettent à jour instantanément

## Points forts de l'application

✅ **Interface intuitive** : Navigation simple et claire
✅ **Design moderne** : Esthétique premium avec effets visuels avancés
✅ **Responsive** : Optimisé pour mobile
✅ **Persistance des données** : Sauvegarde automatique locale
✅ **Export/Import** : Sauvegarde et restauration des données
✅ **Recherche et filtres** : Retrouvez facilement vos plongées
✅ **Statistiques détaillées** : Analysez vos performances
✅ **Aucune dépendance** : Fonctionne 100% hors ligne

## Utilisation

1. **Première utilisation** : Ouvrir `index.html` dans un navigateur moderne
2. **Ajouter une plongée** : Cliquer sur le bouton "+" et remplir le formulaire
3. **Consulter les plongées** : Accéder à la section "Plongées" pour voir l'historique
4. **Analyser les stats** : Consulter la section "Stats" pour les analyses
5. **Exporter les données** : Utiliser la fonction d'export dans "Réglages"

## Améliorations futures possibles

- 🔄 Synchronisation cloud
- 📱 Application mobile native (PWA)
- 🗺️ Intégration de cartes pour localiser les sites
- 📸 Ajout de photos aux plongées
- 🤿 Gestion de l'équipement
- 📅 Planification de plongées futures
- 👥 Partage avec d'autres plongeurs
- 📈 Graphiques avancés et tendances

---

**Version** : 1.0  
**Dernière mise à jour** : Novembre 2025
