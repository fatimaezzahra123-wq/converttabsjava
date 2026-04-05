# ConverterTabsJava — Application Android

Application Android de conversion composée de deux onglets : **Température** (°C ↔ °F) et **Distance** (Km ↔ Miles).

---
## Fonctionnalités

- Deux onglets navigables par glissement ou clic
- Conversion Celsius → Fahrenheit et Fahrenheit → Celsius
- Conversion Kilomètres → Miles et Miles → Kilomètres
- Menu "Quitter" dans la barre d'action
- Confirmation avant fermeture via le bouton Retour

---

## Dépendances (`build.gradle`)

```gradle
implementation 'com.google.android.material:material:1.12.0'
implementation 'androidx.viewpager2:viewpager2:1.0.0'
```

- **material** : fournit `TabLayout`, `AlertDialog` et les composants Material Design
- **viewpager2** : gère le glissement horizontal entre les fragments

---


## Concepts clés

| Concept | Rôle |
|---|---|
| `Fragment` | Morceau d'écran indépendant et réutilisable |
| `ViewPager2` | Gère le glissement entre les fragments |
| `TabLayout` | Barre d'onglets affichée en haut |
| `TabLayoutMediator` | Synchronise les onglets avec les pages du ViewPager |
| `onBackPressed()` | Intercepte le bouton Retour physique |
| `Toast` | Message court affiché si le champ est vide |
| `RadioGroup` | Permet de choisir une option exclusive parmi plusieurs |

---

## Lancer le projet

1. Ouvrir le projet dans **Android Studio**
2. Vérifier les dépendances dans `build.gradle (Module: app)` et faire **Sync Now**
3. Lancer sur un émulateur ou un appareil physique via le bouton **Run
