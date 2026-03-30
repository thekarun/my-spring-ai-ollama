---
description: Create a new repository on GitHub and push the current project
---

This workflow uses the GitHub CLI (`gh`) to create a remote repository and push your local code.

> [!IMPORTANT]
> This requires the GitHub CLI tool to be installed and authenticated (`gh auth login`).

1. Initialize local repository (if not already done).
```powershell
git init
git add .
git commit -m "initial commit"
```

2. Create the remote repository on GitHub.
// turbo
```powershell
# Change 'my-new-repo' to your desired name
gh repo create my-spring-ai-ollama --public --source=. --description "Spring AI with Ollama Demo"
```

3. Push to GitHub.
// turbo
```powershell
git branch -M main
git push -u origin main
```
