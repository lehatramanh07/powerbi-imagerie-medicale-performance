# Tableau de bord Power BI : équipements d'imagerie médicale

![Power BI](https://img.shields.io/badge/Power_BI-DAX-F2C811?logo=powerbi&logoColor=black)
![Données](https://img.shields.io/badge/données-fictives-555)
![Projet](https://img.shields.io/badge/projet_personnel-2025-555)

Exercice de visualisation : à partir de données d'activité **fictives** d'un service d'imagerie (juillet–septembre 2025), comparer l'activité, le coût de maintenance et les erreurs de positionnement de quatre appareils.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc6f0501-c942-49e3-ba0f-587c9df3c985" width="347" alt="Nombre de patients et coût de maintenance par appareil">
  <img src="https://github.com/user-attachments/assets/c872cd95-94c3-40ec-8d98-2a028505ea0e" width="415" alt="Taux d'erreur de positionnement par protocole">
</p>

**En bref.** La radiographie prend en charge le plus de patients pour un coût quasi nul ; le scanner coûte cher mais sert des examens urgents ; l'IRM-01 concentre les erreurs de positionnement. Les données étant inventées et peu nombreuses, ces constats illustrent une démarche, pas une réalité hospitalière.

## Données

Jeu de données créé pour l'exercice : 64 enregistrements journaliers, 940 patients, 4 appareils (IRM-01, IRM-02, scanner CT-01, radiographie XRAY-01). Variables : date, appareil, type d'examen, protocole, durée, nombre de patients, coût de maintenance, erreur de positionnement (oui/non).

## Méthodes

- **Power Query** : typage des dates et des montants, harmonisation des valeurs oui/non.
- **DAX** : mesures de taux d'erreur (enregistrements avec erreur / total) et de durée moyenne par patient. Le code est détaillé dans [`doc/README_FR.md`](doc/README_FR.md).
- **Visualisations** : activité vs coût par appareil, erreurs par protocole et par appareil.

## Résultats

| Appareil | Patients | Coût de maintenance | Enregistrements avec erreur |
|---|---|---|---|
| XRAY-01 | 349 (37 %) | 50 € | 0 / 12 |
| IRM-01 | 233 (25 %) | 1 200 € | 6 / 18 (33 %) |
| CT-01 | 189 (20 %) | 7 380 € | 2 / 19 (11 %) |
| IRM-02 | 169 (18 %) | 0 € | 2 / 15 (13 %) |

Les six erreurs de l'IRM-01 concernent toutes le protocole AVC (« Stroke Protocol »).

## Limites

- **Données fictives** : aucun résultat ne s'applique à un vrai service.
- **Effectifs minuscules** : 6 erreurs en tout sur l'IRM-01 ; aucun intervalle de confiance n'est calculé.
- **Appareil et protocole confondus** : 6 des 7 examens AVC ont été faits sur l'IRM-01. Impossible de savoir si les erreurs viennent de la machine ou du protocole.

## Contenu du dépôt

```
data/   jeu de données fictif (CSV)
doc/    présentation détaillée, mesures DAX et captures du tableau de bord (README_FR.md)
```

Le fichier Power BI (`.pbix`) n'est pas inclus.

*LE Ha Tram Anh — projet personnel, 2025*
