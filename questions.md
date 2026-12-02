# Git and GitHub Questions

## 1. What is the difference between Git and GitHub?
Git is a version control system used to track changes. GitHub is a cloud platform used to host Git repositories.

## 2. What is a remote repository, and why do we need one?
A remote repository is stored on a server like GitHub. It helps us share and back up code.

## 3. What is the difference between git clone and git init?
git init creates a new local repository. git clone copies an existing remote repository.

## 4. What is the difference between git commit and git push?
git commit saves changes locally. git push uploads commits to GitHub.

## 5. What is the difference between git diff, git diff --staged and git diff HEAD?
git diff shows unstaged changes.
git diff --staged shows staged changes.
git diff HEAD shows all changes compared with the last commit.

## 6. What is the difference between git restore <file> and git restore --staged <file>?
git restore <file> discards unstaged changes.
git restore --staged <file> unstages a file without deleting its changes.

## 7. What is the difference between git reset --soft, --mixed and --hard?
--soft removes the commit but keeps changes staged.
--mixed removes the commit and keeps changes unstaged.
--hard removes the commit and working changes.

## 8. Why should you commit often and write clear commit messages?
Frequent commits help track progress and recover changes. Clear messages explain what was changed.
