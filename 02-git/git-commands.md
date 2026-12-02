
# Git Commands Notes

| Command | What it does | Example | What I observed |
|---|---|---|---|
| git config | Sets username and email | git config --global user.name "Rosin" | Username configured |
| git init | Creates a repository | git init | Repository created |
| git clone | Copies remote repository | git clone URL | Repository copied |
| git status | Shows file status | git status | Shows file status |
| git add | Adds files to staging | git add file.txt | File staged |
| git commit | Saves changes locally | git commit -m "Update" | Commit created |
| git log | Shows commit history | git log --oneline | Shows commit history |
| git diff | Shows file differences | git diff | Shows changes |
| git restore | Discards file changes | git restore file.txt | Changes discarded |
| git reset | Moves to an earlier commit | git reset --soft HEAD~1 | Commit undone |
| git remote -v | Shows remote URL | git remote -v | Shows GitHub URL |
| git push | Uploads commits | git push origin main | Changes uploaded |
