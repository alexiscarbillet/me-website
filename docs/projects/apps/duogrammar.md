---
title: DuoGrammar
description: An offline Android app, built with Flutter, to learn the grammar and verbs of French, English, Spanish, Italian and Russian, from A1 to B2.
---

# DuoGrammar

![DuoGrammar icon: Verona, a black cat](../../assets/app-icons/duogrammar.png){ .platform-logo }

An Android app to learn the grammar and the verbs of five languages, explained in English.

`Flutter` `Dart` `Kotlin` `Python` `Android` `GitHub Actions` `YAML content`

## Project overview

**DuoGrammar** covers the part of a language that vocabulary apps often leave out: the rules. It teaches **French, English, Spanish, Italian and Russian** along a path from A1 to B2, with more than 200 lessons in total. Each lesson gives the rule, examples and the usual trap, then exercises. Verona the cat and Nox the dog, the guides of [DuoTech](duotech.md), are here too.

## Key features

<div class="grid cards" markdown>

-   :fontawesome-solid-route:{ .lg .middle } __Learn__

    ---

    A path in four levels, divided into units of lessons, practices and a challenge. A test lets you jump to any later unit.

-   :fontawesome-solid-rotate:{ .lg .middle } __Redo__

    ---

    The rules due today, a mix, past mistakes, or any rule you choose. A rule comes back after 1, 3, 7, 14, then 30 days, and starts again after a mistake.

-   :fontawesome-solid-table-list:{ .lg .middle } __Verbs__

    ---

    Conjugation at will: one tense, as many verbs as you like, with their tables.

-   :fontawesome-solid-plane:{ .lg .middle } __Fully offline__

    ---

    No account, no server and no internet permission. Everything stays on the phone.

</div>

## How it is built

```text
[Content: one YAML file per language]
  ├── 1. Work out the verb tables from the irregular forms only
  ├── 2. Compare every verb form with other projects (verbecc, OpenCorpora, lemminflect)
  ├── 3. Look for spelling, case and agreement mistakes in the Russian sentences
  └── 4. Compile the lessons into the app's JSON files
[GitHub Actions: each push to main]
  └── 5. Test and build the Android app
```

In the exercises, the learner fills a gap, types a word, puts a sentence in order or finds the mistake.

!!! info "Private repository"

    The code and the app are in a private repository.
