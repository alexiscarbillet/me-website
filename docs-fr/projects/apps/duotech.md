---
title: "DuoTech"
description: "Une application Android hors ligne, construite avec Flutter, pour apprendre en profondeur l'infonuagique, Kubernetes, Linux, l'observabilité et l'IA en courtes leçons quotidiennes."
---

# DuoTech

![Icône de DuoTech : Verona, une chatte noire](../../assets/app-icons/duotech.png){ .platform-logo }

Une application Android pour apprendre la technologie en profondeur grâce à de courtes leçons quotidiennes, des bases au niveau expert.

`Flutter` `Dart` `Kotlin` `Android` `GitHub Actions` `Contenu YAML`

## Aperçu du projet

**DuoTech** vise à améliorer ses compétences professionnelles en une dizaine de minutes par jour : comprendre le comportement d'un système, trouver pourquoi il est tombé en panne, découvrir de nouveaux outils et choisir le meilleur pour un produit. Les guides sont Verona, une chatte noire que rien n'impressionne, et Nox, un chien à l'enthousiasme sans fin.

C'est un prototype fonctionnel pour mes amis et moi, qui n'est pas sur le Play Store. Il compte sept parcours complets et plus de 4 000 exercices. Les leçons sont en anglais.

## Parcours

| Domaine | Parcours |
| --- | --- |
| Exploitation | Observabilité, Kubernetes, Linux |
| Infonuagique | Google Cloud, Azure |
| IA | Reconnaissance d'images, Son et parole |

Les trois premiers niveaux du parcours Kubernetes couvrent aussi les certifications KCNA et CKA, avec des tâches à faire sur une vraie grappe.

## Fonctionnalités

<div class="grid cards" markdown>

-   :fontawesome-solid-layer-group:{ .lg .middle } __Quatre niveaux de profondeur__

    ---

    Le premier niveau explique, le deuxième met en pratique, le troisième diagnostique et calcule, le dernier décide et défend un choix. C'est le type de question qui change, pas seulement le nombre de faits.

-   :fontawesome-solid-rotate:{ .lg .middle } __Révision espacée__

    ---

    Chaque concept revient après 1, 3, 7, 14, puis 30 jours, et plus tôt après une erreur.

-   :fontawesome-solid-heart:{ .lg .middle } __Encourager, jamais bloquer__

    ---

    Des points d'expérience, un objectif quotidien, une série de jours et un rappel facultatif, mais ni vies, ni publicités, ni temps d'attente. Un test permet aux plus expérimentés d'avancer plus vite.

-   :fontawesome-solid-plane:{ .lg .middle } __Entièrement hors ligne__

    ---

    Ni compte ni serveur. La compilation échoue si l'application demande un jour l'accès à Internet.

</div>

## Fabrication

```text
[Contenu : un ensemble de fichiers YAML par parcours]
  ├── 1. Vérifier requêtes, configurations et commandes avec les vrais outils
  ├── 2. Jouer les tâches de grappe sur une grappe kind
  └── 3. Compiler les leçons dans les fichiers JSON de l'application
[GitHub Actions : à chaque envoi sur main]
  ├── 4. Vérifier le formatage, analyser et tester
  ├── 5. Construire l'application Android
  └── 6. Refuser une version qui peut accéder à Internet
```

!!! info "Dépôt privé"

    Le code et l'application se trouvent dans un dépôt privé.
