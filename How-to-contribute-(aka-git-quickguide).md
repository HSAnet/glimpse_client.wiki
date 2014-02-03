To contribute to Glimpse you have to create a **fork** of the repository. Use **branches** if you introduce new features.

### Workflow
* Fork private repo (all project members have read access)
* Work (create branch, commit changes, ...)
* Test your changes (!)
* Create pull request for branch (an admin will review and accept/reject)

### Fork Quickguide
_Complete guide here, you should probably read this first: https://help.github.com/articles/fork-a-repo_

* Fork-Button on GitHub.com
* Clone: `git clone https://github.com/username/glimpse_X.git`
* Configure remotes:
```
git remote add upstream https://github.com/HSAnet/glimpse_X.git
git fetch upstream
```
* Save changes in your fork: `git push origin master`
* Get updates from main repo (upstream):
```
git fetch upstream
git merge upstream/master
```
* After you are done with a feature: Create pull request on github for the branch (glimpse_x repository -> Pull Requests -> New pull request)

### Branches Quickguide
Create branch:
```
$ git branch mybranch
# Creates a new branch called "mybranch"
$ git checkout mybranch
# Makes "mybranch" the active branch
```

Merge back (this is normally not needed as you directly request the branch to be pulled into the glimpse repository):
```
$ git checkout master
# Makes "master" the active branch
$ git merge mybranch
# Merges the commits from "mybranch" into "master"
$ git branch -d mybranch
# Deletes the "mybranch" branch
```