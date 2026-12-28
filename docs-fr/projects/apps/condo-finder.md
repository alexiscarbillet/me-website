---
title: "Condo Finder"
description: "Un pipeline géospatial en Python qui note les condos canadiens selon le transport, les épiceries, les parcs, la sécurité, le bruit et le risque d'inondation, avec des données ouvertes et de vrais trajets à pied."
---

# Condo Finder

![Icône de Condo Finder : un immeuble dans un repère de carte](../../assets/app-icons/condo-finder.svg){ .platform-logo }

Un pipeline géospatial qui classe les condos canadiens selon ce qui les entoure, à partir de données ouvertes.

`Python` `GeoPandas` `Shapely` `OSMnx` `OpenStreetMap` `GTFS` `Leaflet`

## Aperçu du projet

**Condo Finder** donne à chaque condo une note de qualité de vie de 0 à 100, puis un indice de valeur : le nombre de points par tranche de 100 000 $. Il lit les données foncières publiques de dix villes : Calgary, Edmonton, Winnipeg, Vancouver, Montréal, Québec, Halifax, Moncton, Saint-Jean et Fredericton. Le résultat est un seul rapport HTML, avec une carte, des filtres et le détail de chaque note.

Les prix sont surtout des évaluations municipales, et non des annonces en cours. On peut ajouter des exportations d'annonces en fichiers CSV.

## Ce qui compte dans la note

| Critère | Poids |
| --- | --- |
| Transport : train, métro ou autobus fréquent | 30 % |
| Épiceries | 25 % |
| Parcs | 15 % |
| Services de sécurité | 15 % |
| Vie nocturne | 10 % |
| Pôles de travail | 5 % |

Le bruit des autoroutes, des voies ferrées et des grandes rues enlève des points, tout comme le risque d'inondation. Les logements trop près d'une autoroute, d'une voie ferrée ou d'une zone inondable connue sont exclus.

## Fonctionnalités

<div class="grid cards" markdown>

-   :fontawesome-solid-person-walking:{ .lg .middle } __De vrais trajets à pied__

    ---

    Les distances suivent les rues et les sentiers d'OpenStreetMap : une rivière ou une autoroute compte donc pour le détour qu'elle impose.

-   :fontawesome-solid-bus:{ .lg .middle } __Seulement les autobus fréquents__

    ---

    Un arrêt compte quand un autobus passe au moins toutes les 15 minutes en semaine, d'après les horaires des sociétés de transport.

-   :fontawesome-solid-circle-question:{ .lg .middle } __Franc sur les données manquantes__

    ---

    Chaque note indique la part de données sur laquelle elle repose, et un logement dont les risques n'ont pas pu être vérifiés est marqué « non vérifié ».

-   :fontawesome-solid-calendar-check:{ .lg .middle } __Des prix comparables__

    ---

    Les prix d'années différentes sont ramenés à une même date avec les indices de Statistique Canada.

</div>

## Architecture

```text
[Données ouvertes : portails des villes, rôles d'évaluation, horaires, OpenStreetMap]
  ├── 1. Collecter et normaliser les condos de chaque ville
  ├── 2. Ramener les prix à une même date
  ├── 3. Mesurer les trajets vers les transports, commerces, parcs et services
  ├── 4. Vérifier les autoroutes, voies ferrées et zones inondables
  ├── 5. Noter et classer
  └── 6. Produire le rapport HTML et un fichier CSV
```

Données cartographiques © les contributeurs d'[OpenStreetMap](https://www.openstreetmap.org/copyright).

!!! info "Dépôt privé"

    Le code et le rapport se trouvent dans un dépôt privé.
