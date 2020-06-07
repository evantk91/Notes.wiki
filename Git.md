## Basic Git Workflow
* **git init** - sets up all the tools Git needs to begin tracking changes made to the project
* git projects are made of three parts:
   1. Working Directory
   2. Staging Area - lists the changes you make to the working directory
   3. Repository - stores those changes as different versions of the project
* **git status** - tracks status of changes
* **git add** - adds file to the staging area
* **git diff** - check the differences between the working directory and the staging area
* **git commit** - permanently stores changes from the staging area inside the repository

  ```
  git commit -m "message"
  ```
* **git log** - displays list of commits
## Git Backtracking
* **head commit** - git commit you are currently on

   ```
   git show HEAD
   ```
* To restore the directory to exactly as it did when you made the last commit

   ```
   git checkout HEAD filename
   ```
* To resets the file in the staging area to be the same as the head commit,

   ```
   git reset HEAD filename
   ```
* You can also reset to a specified commit,

   ```
   git reset commit_SHA
   ```
## Git Branching
* allows experimentation with different versions of the project
* separate branches have no affect on the master branch until merged
* To check current branch,

  ```
  git branch
  ```
* To create a new branch,

  ```
  git branch branch_name
  ```
* To switch to a new branch,
  
  ```
  git checkout branch_name
  ```
* To update master branch with current branch,

  ```
  git merge branch_name
  ```
* **merge conflict** - occurs when master and branch have differences
* merge conflicts occur when the branch is merged into master
* git indicates the conflict as follows:

  ```
  <<<<<<< HEAD
  master version of line
  =======
  fencing version of line
  >>>>>>> fencing
  ```
* To resolve, delete the markups and leave the version of the code chosen
* After the branch has been integrated into master, it has served its purpose and can be deleted,

  ```
  git branch -d branch_name
  ```

## Git Teamwork
* Git offers a suite of collaboration tools to make working with others on a project easier
* remote git repository - allows multiple collaborators to work on the same Git project from different locations
* To get local copy of a remote repository, use the **clone** command:

  ```
  git clone remote_location clone_name
  ```

* the remote addressed is named **origin** on the local repository
* the list of remote branches are displayed by calling
  
  ```
  git remote -v
  ```
* To see if changes have been made to the remote and to bring down changes to a local branch,

  ```
  git fetch
  ```

* fetch does not merge the changes to the local repo, but creates a local remote branch
* workflow for Git collaborations:
  * Fetch and merge changes from the remote
  * Create a branch to work on a new project feature
  * Develop the feature on your branch and commit your work
  * Fetch and merge from the remote again
  * Push your branch up to remote for review
* To push your remote branch up to master for review and merging, 

  ```
  git push origin head
  ```