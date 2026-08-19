* How git tracks changes
   * working directory -> staging -> repository
* Deleting, untracking and unstaging
   * `git log` - shows commit history
   * `git restore --staged <filename>` - removes change from staging area
   * `git restore <filename>` - restore file to last commit
   * `git rm --cached <filename>` - git stops tracking the file
* commit history
   * `git log --oneline` - condensed history
   * `git show <hash>` - commit details
   * `git log --stat` - history with additional details
   * `git diff <hash1> <hash2>` - prints diff between two commits
* undoing changes
   * `git revert` - undoes previous commit by making a new commit
   * `git reset` - moves project back to previous commit, leaves working directory and unstages changes
   * `git reset --hard` - rewind completely to commit, changes working directory
   * `git reflog` - notebook of all changes
* `.gitignore` - lists files to be ignored by git operations
* branching
   * `git branch` - creates new branch
   * `git switch` - switches branches
   * `git switch -c <branch-name>` - creates and switches to new branch
   * `git merge` - brings the feature branch into target history
   * `git branch -d` - deletes branch
* different types of merges
   * merge commit - preserves commit history, causes merge conflict
   * squash merge (git merge --squash) - squashes into a single commit, cleaner history on main branch
* merge commands
   * `git merge --abort` - aborts the merge if you dont want to resolve merge conflict
* stashing changes
   * `git stash push` - puts changes into a stash and cleans the working tree
   * `git stash pop` - takes the changes from the stash
   * `git stash push -u` - stashes untracked files as well  
   * `git stash push -m` - adding a stash message
   * `git stash list` - lists all stored stashes
* amending changes
   * `git commit --amend` - instead of creating a new commit you can amend commits
* shortcuts
   * `git commit -am` - stages and commits all changes
* Github
   * issues - track anything that needs attention
   * branches can be made linked to a specific issue
   * draft PRs
   * rebasing
      * rebases where local branch diverges from
      * merge conflicts can be resolved locally
   * forking