Git repository operations
--------------------------

Collective:
  - function: collect data about git repositories / check status of all repos
    script: git-status-check-all

  - function: pull all repos
    script: git-pull-all

Individual:
  - function: create / init repo
    script: git-init-t7-repo

  - function: clone repo
    script: git-clone-t7

  - function: add all untracked files, commit with comments, and push
    script: git-commit-push

  - function: show git log
    script: git-log

  - function: get remote url of repo
    script: git-remote-url

  - function: delete branch local and remote
    script: git-branch-delete

  - function: clean up unused references
    script: git-cleanup-ref

  - function: push on remote in case remote has upper remote. ex.: remote on t7 Git server has upper remote on GitHub
    script:

  - function: delete repo (what to do if repo was deleted on Git server but user still try to sync?)
    script:

