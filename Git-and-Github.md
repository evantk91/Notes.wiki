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