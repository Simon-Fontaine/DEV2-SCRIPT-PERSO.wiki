# Documentation du Gestionnaire d'Inventaire

## 1. Fonctionnalités (SMART)

### Gestion des Fichiers CSV
- **Spécifique**: Consolide automatiquement tous les fichiers CSV du répertoire 'data'
- **Mesurable**: Valide la présence des colonnes requises (name, quantity, unit_price, category)
- **Atteignable**: Utilise pandas pour la lecture et manipulation des données
- **Réaliste**: Gère les erreurs de lecture et formats incorrects
- **Temporel**: Traitement immédiat à l'exécution du programme

### Recherche et Filtrage
- **Spécifique**: Permet la recherche par nom, catégorie, et fourchette de prix
- **Mesurable**: Retourne les résultats exacts correspondant aux critères
- **Atteignable**: Implémente des filtres combinables
- **Réaliste**: Interface en ligne de commande intuitive
- **Temporel**: Résultats instantanés

### Génération de Rapports
- **Spécifique**: Crée des rapports statistiques détaillés
- **Mesurable**: Calcule les totaux, moyennes et métriques par catégorie
- **Atteignable**: Export en CSV ou affichage console formaté
- **Réaliste**: Utilise les bibliothèques standards Python
- **Temporel**: Génération à la demande

### Alertes de Stock
- **Spécifique**: Identifie les produits en stock faible (<10 unités)
- **Mesurable**: Liste précise des produits concernés
- **Atteignable**: Intégré aux commandes de recherche
- **Réaliste**: Seuil configurable
- **Temporel**: Vérification en temps réel

## 2. Rapport sur l'utilisation des outils d'IA

### Outils Utilisés

1. **ChatGPT (GPT-4o)**
   - Génération de la structure initiale du projet
   - Aide à l'implémentation des tests unitaires
   - Correction et amélioration du code

2. **GitHub Copilot**
   - Complétion de code en temps réel
   - Suggestions pour la documentation
   - Aide à la rédaction des commentaires

### Retour d'Expérience

#### Ce qui a bien fonctionné
- Structure modulaire générée par l'IA très propre et maintenable
- Tests unitaires complets avec de bonnes couvertures
- Documentation claire et précise

#### Défis rencontrés
- Nécessité de retravailler certaines validations de données
- Besoin d'adapter le code généré pour gérer plus de cas d'erreur
- Certaines personnalisations nécessaires 


[Liens vers la vidéo d'explication](https://youtube.com)