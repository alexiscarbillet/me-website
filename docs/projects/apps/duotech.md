---
title: DuoTech
description: An offline Android app, built with Flutter, to learn cloud, Kubernetes, Linux, observability and AI in depth through short daily lessons.
---

# DuoTech

![DuoTech icon: Verona, a black cat](../../assets/app-icons/duotech.png){ .platform-logo }

An Android app to learn technology in depth through short daily lessons, from the basics to expert level.

`Flutter` `Dart` `Kotlin` `Android` `GitHub Actions` `YAML content`

## Project overview

**DuoTech** aims to improve professional skills in about ten minutes a day: understand how a system behaves, find out why it broke, discover new tools, and choose the best one for a product. The guides are Verona, an unimpressed black cat, and Nox, an endlessly enthusiastic dog.

It is a working prototype for my friends and me, and is not on the Play Store. It has seven complete tracks and more than 4,000 exercises.

## Tracks

| Field | Tracks |
| --- | --- |
| Operations | Observability, Kubernetes, Linux |
| Cloud | Google Cloud, Azure |
| AI | Image recognition, Sound and speech |

The first three levels of the Kubernetes track also cover the KCNA and CKA certifications, with tasks to do on a real cluster.

## Key features

<div class="grid cards" markdown>

-   :fontawesome-solid-layer-group:{ .lg .middle } __Four levels of depth__

    ---

    Foundations explains, Practitioner uses, Advanced diagnoses and calculates, Expert decides and defends a choice. The kind of question changes, not only the number of facts.

-   :fontawesome-solid-rotate:{ .lg .middle } __Spaced review__

    ---

    Each concept comes back after 1, 3, 7, 14, then 30 days, and sooner after a mistake.

-   :fontawesome-solid-heart:{ .lg .middle } __Encourage, never block__

    ---

    XP, a daily goal, a streak and an optional reminder, but no lives, adverts or waiting times. A test lets experienced learners skip ahead.

-   :fontawesome-solid-plane:{ .lg .middle } __Fully offline__

    ---

    No account and no server. The build fails if the app ever asks for the internet permission.

</div>

## How it is built

```text
[Content: one set of YAML files per track]
  ├── 1. Check queries, configurations and commands with the real tools
  ├── 2. Play the cluster tasks on a kind cluster
  └── 3. Compile the lessons into the app's JSON files
[GitHub Actions: each push to main]
  ├── 4. Check formatting, analyze and test
  ├── 5. Build the Android app
  └── 6. Refuse a build that can access the internet
```

!!! info "Private repository"

    The code and the app are in a private repository.
