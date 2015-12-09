We use the branch model described here: http://nvie.com/posts/a-successful-git-branching-model/

![Branching](http://nvie.com/img/git-model@2x.png)

Summary of branches:
- **master** for release software (everything pushed here is built at http://distributor.measure-it.net/packages/)
- **develop** for developing before pushing to master (everything pushed here is built at http://distributor.measure-it.net/packages_dev/)
- tag releases after pushing to master
- feature-branches to develop a feature, only on a developer-fork, not on the glimpse_client repo
- release-branches (**release-***) as a interim step from develop to master (polishing etc.) (branches off from develop and merges back to develop and master)
- hotfix-branches (**hotfix-***) for important and unexpected problems (branches off from master and merges back to develop and master)

Workflow for pushing new version to master:
- commit version update on develop
- set version tag for this commit
- push to develop and master
- write release note for tag