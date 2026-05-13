# Petdex Submission

Run these commands from this repository root:

```powershell
npx petdex login
npx petdex submit .
```

Or submit the already-installed local pet:

```powershell
npx petdex submit "$env:USERPROFILE\.codex\pets\liebao"
```

Expected package shape:

```text
pet.json
spritesheet.webp
```

The current spritesheet is `1536x1872` RGBA and has passed `validate_atlas.py`.
