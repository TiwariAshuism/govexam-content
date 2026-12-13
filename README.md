# GovExam Content

Public, read-only content transport for the GovExam mobile application.

## Live application contract

The app reads [`index.json`](index.json). Only reviewed runtime packs may be
listed there. The live index is intentionally empty until questions have
verified answers, subject/topic classification, reviewed bilingual parity,
explanations, and approved publication rights.

## Intake archive

`intake/` contains machine-extracted authoring drafts for editorial review.
These files are not application packs and must never be added directly to the
live index.

Every intake release includes its extraction report, paper inventory, draft
questions, and review queue. A structurally valid draft is not necessarily a
factually verified or publishable question.
