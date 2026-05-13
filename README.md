# 猎宝

猎宝 is a Codex desktop pet package for a lazy, bone-masked rogue research companion.

This repository is arranged as a Petdex-ready pet package:

- `pet.json`
- `spritesheet.webp`
- `liebao.zip`

QA artifacts are included under `qa/`, including the contact sheet, a white-background idle preview, and validation output.

## Install Locally

Copy this repository's `pet.json` and `spritesheet.webp` into:

```text
%USERPROFILE%\.codex\pets\liebao\
```

Then restart Codex if needed and select 猎宝 in:

```text
Settings > Appearance > Pets
```

## Petdex

The root directory contains the required `pet.json` and `spritesheet.webp`, so it can be submitted as a Petdex-compatible package:

```powershell
npx petdex login
npx petdex submit .
```

## Pets Codex

For Pets Codex, add this folder to the catalog repository and add the matching `catalog.json` entry from `submit/petscodex-catalog-entry.json`.

## Notice

Fan-made generated artwork. This project is not affiliated with or endorsed by any roguelike card game, its creators, or its publishers.
