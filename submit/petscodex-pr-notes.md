# Pets Codex PR Notes

Suggested PR title:

```text
Add liebao Codex pet
```

Files to add or update in `mn8821236/petscodex`:

```text
liebao/pet.json
liebao/spritesheet.webp
catalog.json
```

Add this object to the `pets` array in `catalog.json`:

```json
{
  "id": "liebao",
  "displayName": "猎宝",
  "description": "A lazy bone-masked rogue research companion for Codex.",
  "path": "liebao"
}
```

Do not include `qa/` or `submit/` in the Pets Codex catalog repository unless the maintainer asks for them.
