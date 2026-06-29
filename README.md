# TP01 — Calculateur d'Indice de Masse Corporelle (IMC)

## Objectifs

Ce premier TP introduit le développement Android natif à travers une application simple de calcul d'IMC. L'idée était de se familiariser avec :

- La structure d'un projet Android (Gradle, manifest, ressources)
- Les composants UI de base (EditText, Button, TextView, ImageView)
- La gestion des événements (setOnClickListener)
- La séparation du code en couches (model, service, ui)
- Le formatage des nombres avec DecimalFormat (locale française)

## Structure de l'application

Le code est organisé en trois packages distincts :

- **`model`** — `ImcResult` et l'enum `ImcCategory` qui associe chaque catégorie à un label et une image
- **`service`** — `ImcCalculator` qui contient la logique métier (calcul et classification)
- **`ui`** — `MainActivity` avec la gestion des champs de saisie et l'affichage du résultat

Cette séparation permet de faire évoluer l'interface sans toucher à la logique métier.

## Fonctionnalités

- Saisie du poids (kg) et de la taille (cm) avec validation des champs
- Calcul de l'IMC selon la formule standard : poids / (taille en m)²
- Classification automatique en 5 catégories visuelles :
  - Maigreur (< 18.5)
  - Normal (18.5–25)
  - Surpoids (25–30)
  - Obésité modérée (30–40)
  - Obésité sévère (> 40)
- Affichage du résultat avec une image représentative pour chaque catégorie
- Gestion des erreurs : champs vides, valeurs négatives, format incorrect

## Captures d'écran

| Écran de calcul | Résultat IMC |
|---|---|
| ![imc-1](./assets/source-images/imc-1.png) | ![imc-2](./assets/source-images/imc-2.png) |

Les images sources sont dans le dossier `assets/source-images/`, reprises depuis le support de cours et retravaillées pour l'application.

## Build & exécution

```bash
cd IMCApp
./gradlew assembleDebug
```

L'APK généré se trouve dans `IMCApp/app/build/outputs/apk/debug/`.

## Remarques

- L'application est en français (strings.xml) et utilise le format de nombre français (virgule décimale)
- L'icône de l'application est une image IMC intégrée via le dossier drawable
- Testée sur API 35 (émulateur et physique)
