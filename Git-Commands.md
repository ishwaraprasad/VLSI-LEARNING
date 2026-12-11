# Essential Git Commands Reference

1. **`git init`** – Initializes a new local Git repository in the current project folder.
2. **`git clone <url>`** – Downloads an existing remote repository and its full commit history onto your local computer.
3. **`git status`** – Displays the current state of the working directory and staging area (untracked, modified, or staged files).
4. **`git add <file>`** – Stages specific file changes so they are ready to be included in the next commit (`git add .` stages all changes).
5. **`git commit -m "<message>"`** – Records staged changes as a permanent snapshot in the repository history with a descriptive message.
6. **`git log --oneline`** – Displays a condensed, single-line list of past commits along with their short commit hashes.
7. **`git branch`** – Lists all local branches in the repository and highlights the currently active branch.
8. **`git checkout -b <branch-name>`** – Creates a new branch and immediately switches your working directory to it.
9. **`git merge <branch-name>`** – Combines changes from the specified branch into your currently active branch.
10. **`git push origin <branch-name>`** – Uploads your local commits from the specified branch to the remote repository on GitHub.
11. **`git pull origin <branch-name>`** – Fetches the latest changes from the remote repository and merges them into your local branch.
12. **`git diff`** – Shows line-by-line differences between unstaged changes in your working directory and the last commit.