

## Prerequisites
- [[Git](https://git-scm.com/downloads)](https://git-scm.com/downloads) installed (check with `git --version` in a terminal)
- A [[GitHub](https://github.com/)](https://github.com) account
- [[VS Code](https://code.visualstudio.com/)](https://code.visualstudio.com/) installed

---

## Option A: Clone an Existing GitHub Repo

1. Open VS Code.
2. Press `Cmd/Ctrl + Shift + P` to open the Command Palette.
3. Type and select **Git: Clone**.
4. Paste the repository URL (found under the green **Code** button on GitHub).
5. Choose a local folder to save the cloned repo.
6. Click **Open** when VS Code prompts you.

---

## Option B: Push a Local Project to GitHub

1. Open your project folder in VS Code (`File > Open Folder`).
2. Open the **Source Control** panel (`Ctrl/Cmd + Shift + G`).
3. Click **Initialize Repository** if the folder isn't already a Git repo.
4. Stage your changes (click the `+` next to files, or "Stage All Changes").
5. Enter a commit message and click the checkmark (✓) to commit.
6. Click **Publish Branch**.
7. Sign in to GitHub if prompted, and confirm repo creation (public or private).

---

## First-Time Setup Notes
- If VS Code doesn't detect Git, install it and restart VS Code.
- To sign into GitHub manually: click the **Accounts** icon in the bottom-left corner of VS Code.
- You can also connect via SSH keys or GitHub CLI (`gh auth login`) for authentication instead of the browser popup.

---

## Common Commands (Terminal Alternative)

```bash
# Clone a repo
git clone https://github.com/username/repo-name.git

# Initialize a new repo
git init

# Add a remote
git remote add origin https://github.com/username/repo-name.git

# Stage, commit, and push
git add .
git commit -m "Initial commit"
git push -u origin main
```

---

## Troubleshooting
- **Authentication failed**: Re-sign into GitHub via the Accounts icon, or set up a Personal Access Token.
- **Remote already exists**: Run `git remote -v` to check, then `git remote set-url origin <new-url>` if needed.
- **Branch name mismatch**: GitHub defaults to `main`; older Git installs may default to `master`. Rename with `git branch -M main`.