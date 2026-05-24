Here we list conventions and guidelines related to the project.

## Branch Rules

A ruleset for this repository defines allowed branch names. Depending on the nature of the content you will work on, a branch can either be a _feature branche_, a _bug fix branch_ or a _documentation branch_.

- **Feature branch**: concerns the implementation of new functionalities. The branch name shall be perfixed with `feature/<number of issue>/` where \<number of issue\> is an open issue. A feature branch shall reference an issue, which means the details of a feature shall first be formalized in a concrete issue with a clear goal and plan of execution before the creation of a branch. 
- **Bugfix branch**: concerns addressing known issues that creates impediment in the regular flow of the application. The branch name shall be perfixed with `bugfix/<number of issue>/` where \<number of issue\> is an open issue. A bug fix branch shall reference an issue, which means the details of the bug to fix shall first be formalized in a concrete issue with a clear goal and plan of execution before the creation of a branch. 
- **Documentation branch**: concerns updates of Markdown files and housekeeping, not related to major changes of the code base. The branch name shall be prefixed with `doc/<number of issue>/` where \<number of issue\> is an open issue.

In all the cases, a brief explanation of the goal you planned to achieved shall follow the prefix.

| Branch Type   | Regex                |
|:--------------|:---------------------|
|Feature        | ^feature/[0-9]+/.*$  |
|               | ^feature/.*$         |
|Bug Fix        | ^bugfix/[0-9]+/.*$   |
|               | ^bugfix/.*$          |
|Documentation  | ^doc/[0-9]+/.*$      |
|               | ^doc/.*$             |

In general, for easier documentation and improved history inspection, it is advise to reference concrete issues in the branch name. If for any reason you are unable to follow the procedure, branch names without an issue number are still supported.

On top on user-defined branches, there exist some additional ones that shall not be deleted:

- **main**: source of truth of the current state of the latest deployed version. It is **protected**
- **dev**: this is the branch used to develop new features. Usually, you shall create a new branch starting from dev.
- **release-candidate**: the purpose of this branch is to batch features and bugfixes for release.

While you can still branch from _main_ and directly merge from _dev_ into _main_, the advised procedure is:

1. Create a new branch from **dev** to work on a new feature, bugfix, etc
2. Once happy with the state of the implementation, open a pull request into **dev**
3. Periodically, dev will be merged into **release-candidate**
4. Periodically, a new release is scheduled by merging release-candidate into **main**

## Commit Messages

Each commit message shall follow the following pattern:

```
^#\d+[\s-].*$
```

For instance: `#1234 Implemented XYZ` is a valid commit message related to issue 1234.

This ensure each commit is associated with an existing issue, helping in tracking relevant changes on GitHub.

The script `githooks/commit-msg` verify the content of the commit message. Feel free to activate it to help with consistent commit messages:

```bash
cp ./githooks/commit-msg .git/hooks
# Any hook in the .git/hooks/ folder shall be executable for git to invoke it
chmod u+x .git/hooks/commit-msg
```

## Pull Requests on Main

The default branch of this repository is the _main_ branch. The main branch is protected (i.e., no direct push are allowed).

Usually, you want to work on a separate branch and open a pull request into main as soon as you're done with it.

The pull request **shall squash commits** for better readability. Moreover, the title of the pull request **shall contain** one of the following tags:

- \[MAJOR\]
- \[MINOR\]
- \[PATCH\]
- \[NO-RELEASE\]

Based on the tag used (except \[NO-RELEASE\]), new images will be pushed to the registry with the updated version.

Based on the title, a new version for the release is computed (logic defined in `.releaserc.json`).

## Issue Templates
<!-- TODO: Brief explanation; link to files -->

## PR Templates
<!-- TODO: Brief explanation; link to files -->
