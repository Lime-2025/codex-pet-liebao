# GitHub Upload

This folder is already shaped like the reference pet project:

```text
pet.json
spritesheet.webp
liebao.zip
qa/
submit/
README.md
```

## Option A: GitHub Web

1. Create a new GitHub repository, for example `codex-pet-liebao`.
2. Upload all files from this folder.
3. Keep `pet.json` and `spritesheet.webp` at the repository root.
4. Add a short description:

```text
A Codex desktop pet package for 猎宝, a lazy bone-masked rogue research companion.
```

## Option B: Local Git

Set repository-local identity if Git asks for it:

```powershell
git config user.name "YOUR_GITHUB_NAME"
git config user.email "YOUR_GITHUB_EMAIL"
```

Then:

```powershell
git add .
git commit -m "Add Liebao Codex pet"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/codex-pet-liebao.git
git push -u origin main
```

Do not run the final `git push` until you are ready to publish.
