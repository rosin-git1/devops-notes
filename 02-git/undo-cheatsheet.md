# Git Undo Cheatsheet

## 1. Undo unwanted file changes
git restore filename

## 2. Unstage a file
git restore --staged filename

## 3. Undo the last commit but keep changes staged
git reset --soft HEAD~1

## 4. Undo the last commit and keep changes unstaged
git reset --mixed HEAD~1

## 5. Completely remove the last commit and changes
git reset --hard HEAD~1

Warning: git reset --hard permanently removes uncommitted changes.
