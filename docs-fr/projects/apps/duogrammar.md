---
title: "DuoGrammar"
description: "Une application Android hors ligne, construite avec Flutter, pour apprendre la grammaire et les verbes du français, de l'anglais, de l'espagnol, de l'italien et du russe, de A1 à B2."
---

# DuoGrammar

![Icône de DuoGrammar : Verona, une chatte noire](../../assets/app-icons/duogrammar.png){ .platform-logo }

Une application Android pour apprendre la grammaire et les verbes de cinq langues, avec des explications en anglais.

`Flutter` `Dart` `Kotlin` `Python` `Android` `GitHub Actions` `Contenu YAML`

## Aperçu du projet

**DuoGrammar** couvre ce que les applications de vocabulaire laissent souvent de côté : les règles. Elle enseigne le **français, l'anglais, l'espagnol, l'italien et le russe** le long d'un parcours de A1 à B2, avec plus de 200 leçons au total. Chaque leçon donne la règle, des exemples et le piège habituel, puis des exercices. Verona la chatte et Nox le chien, les guides de [DuoTech](duotech.md), sont aussi de la partie.

## Fonctionnalités

<div class="grid cards" markdown>

-   :fontawesome-solid-route:{ .lg .middle } __Apprendre__

    ---

    Un parcours en quatre niveaux, divisé en unités de leçons, d'exercices et d'un défi. Un test permet de sauter à n'importe quelle unité suivante.

-   :fontawesome-solid-rotate:{ .lg .middle } __Refaire__

    ---

    Les règles à revoir aujourd'hui, un mélange, les erreurs passées ou la règle de son choix. Une règle revient après 1, 3, 7, 14, puis 30 jours, et recommence après une erreur.

-   :fontawesome-solid-table-list:{ .lg .middle } __Verbes__

    ---

    La conjugaison à volonté : un temps, autant de verbes que l'on veut, avec leurs tableaux.

-   :fontawesome-solid-plane:{ .lg .middle } __Entièrement hors ligne__

    ---

    Ni compte, ni serveur, ni accès à Internet. Tout reste sur le téléphone.

</div>

## Fabrication

```text
[Contenu : un fichier YAML par langue]
  ├── 1. Déduire les tableaux de verbes à partir des seules formes irrégulières
  ├── 2. Comparer chaque forme avec d'autres projets (verbecc, OpenCorpora, lemminflect)
  ├── 3. Chercher les fautes d'orthographe, de cas et d'accord dans les phrases russes
  └── 4. Compiler les leçons dans les fichiers JSON de l'application
[GitHub Actions : à chaque envoi sur main]
  └── 5. Tester et construire l'application Android
```

Dans les exercices, on complète une phrase, on écrit un mot, on remet une phrase en ordre ou on trouve l'erreur.

!!! info "Dépôt privé"

    Le code et l'application se trouvent dans un dépôt privé.
