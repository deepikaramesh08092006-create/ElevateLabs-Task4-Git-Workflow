# Git Commands Reference

## Repository Commands

git init
git status

## Staging and Commit Commands

git add .
git commit -m "Commit message"

## Branch Commands

git branch
git switch main
git switch dev
git switch -c feature/example

## Remote Repository Commands

git remote -v
git push -u origin main
git pull origin main

## Merge and History Commands

git merge
git log --oneline --graph --all

## Tag Commands

git tag -a v1.0.0 -m "Version 1.0.0"
git push origin v1.0.0

## Git Ignore

.gitignore is used to exclude unnecessary files
from Git tracking.