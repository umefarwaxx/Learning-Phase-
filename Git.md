### ✅ Step 1: Yeh Cheatsheet Content Copy Karo

**📄 `git-cheatsheet.md` File Content:**

````markdown
# 🧠 Git & GitHub Beginner Cheat Sheet (in Urdu)

---

## ✅ Initial Git Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
````

---

## 🚀 SSH Project with Git

```bash
cd your-project-folder
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/umefarwaxx/repo-name.git 
git remote add origin git@github-sister:umefarwaxx/repo-name.git 
git push -u origin main
```

---

## 🔁 Daily Workflow

```bash
git status
git add .
git commit -m "Your commit message"
git push
```

---

## 🔄 Pull GitHub Changes Locally

```bash
git pull origin main
# OR if divergent branches error:
git pull origin main --no-rebase
```

---

## 🌿 Branch Workflow

```bash
git checkout -b feature/screen-name
...code...
git add .
git commit -m "Add new feature"
git checkout main
git merge feature/screen-name
git branch -d feature/screen-name
git push
```

🗑️ Delete Remote Branch:

```bash
git push origin --delete feature/screen-name
```

---

## 🧾 Useful Commands

| Command         | Explanation          |
| --------------- | -------------------- |
| `git status`    | Check changes        |
| `git log`       | Show commit history  |
| `git diff`      | See file differences |
| `git branch`    | See branches         |
| `git remote -v` | Show remote URL      |
| `git clone URL` | Download GitHub repo |

---

## 🚫 Never Push These Files

* `.env`
* `build/`
* `.dart_tool/`
* `.idea/`, `.vscode/`
* `*.apk`, `*.ipa`
* `.DS_Store`

---

## 📌 Recommended `.gitignore` for Flutter

```gitignore
# Dart/Pub
.dart_tool/
.packages
.pub-cache/
build/

# IDEs
.vscode/
.idea/
*.iml

# Others
*.log
.env
*.apk
*.ipa
*.DS_Store
```

---

## 🔐 Pro Tips

* Always pull before push: `git pull origin main`
* Commit with message: `git commit -m "message"`
* Don’t commit secret keys, passwords

````

---

### ✅ Step 2: Save This as a File in Your GitHub Repo

1. VS Code open karo ya terminal se:
```bash
touch git-cheatsheet.md
````

2. Paste the above content inside this file.

3. Then run:

```bash
git add git-cheatsheet.md
git commit -m "Add Git & GitHub Cheat Sheet"
git push
```

###🔴 1. Delete Git Tracking (Local Repo Cleanup)
```bash
rm -rf .git
Ye command current project folder se git ka sara tracking data delete kar degi. (repo "untracked" ho jayega)
---
