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
# Creates a new local branch called "mybranch"
$ git push origin mybranch
# Pushes the branch to github
$ git checkout mybranch
# Makes "mybranch" the active branch
```

Merge back via pull request, later you may delete the branch:
```
$ git checkout master
$ git branch -d mybranch
# Deletes the local branch
$ git push origin --delete mybranch
# Deletes the remote branch
```

### Commit message format

Taken from the git-commit(1) man page:
> Though not required, it’s a good idea to begin the commit message with a single short (less than
> 50 character) line summarizing the change, followed by a blank line and then a more thorough
> description. The text up to the first blank line in a commit message is treated as the commit
> title, and that title is used throughout Git.

### Writing a measurement

* prepare(): check definition and own preconditions (true on success, false on failure)
* start(): start measurement (true on success, false on failure), continue asynchronously
* errors: use setErrorString(QString) in prepare and start and return false (synchronous), use emit error(QString) if something goes wrong after start (asynchronous)
* result(): return a Result(QVariant), if you have a glimpse-measurement-peer use Result(QVariant, QUuid) to identify the have an identification of the results for both sides