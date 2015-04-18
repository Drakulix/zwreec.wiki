[Git](http://www.git-scm.com) is a [open
source](https://en.wikipedia.org/wiki/GNU_General_Public_License) [distributed
version control](https://en.wikipedia.org/wiki/Distributed_revision_control)
system developed in 2005 by Linus Torvalds for the Linux kernel and is now one
of the most used version control systems. 

Version control systems in general are used to manage and log the history of
changes for a set of documents, web sites or source code. The idea is to track
all changes for a project (have a history of changes), to allow to revert back
to a previous version (restore a working copy), to work on parallel on different
versions (release and beta branch) and to archive the individual stages of a
project (release versions). Version control also makes collaboration on projects
easier by allowing for different workflows, for example through the usage of
*feature branches*.

Git in particular was build to be fast, scalable, fully distributed and easy to
use. Since Git does not require a central server, everyone can set up a new
source code repository anytime.

## Using Git

In its basic form, Git is an command line program, therefore this guide will use
the command line for all examples. There are quite a number of different
programs with graphical user interface for Git, but most of the concepts are
identical between CLI and GUI.

### Installation

Many Linux Distributions nowadays come with Git pre-installed. On FreeBSD Git
can be installed from the ports tree from `devel/git`. OS X Users will need to
install the 'Command Line Tools for Xcode' using `xcode-select --install`. After
following the instructions on screen, Git will be installed alongside many other
cli-programs.

### Git Tutorial

For a full tutorial about Git, I can only recommend [Atlassian's Git
Tutorial](https://www.atlassian.com/git/tutorials/setting-up-a-repository).
Everyone should be familiar with the Sections 'Getting Started' and
'Collaborating > Syncing | Collaborating > Using Branches'

### Git Workflow with Feature Branches

Gits branching system allows for a variety of different workflows. One of the
most widely used is the Feature-Branch workflow.

When Collaborating with a group of people, working on the same branch can
become quite the hassle when trying to update the local repository with
upstream changes. The central idea of the feature branch workflow is to create
a new branch for every new feature. All changes and new files needed for the
feature are added only to that branch---the other branches stay unaffected. When
the feature is fully implemented, one merges the changes from the feature branch
into the main branch.

#### Example Workflow

1. Scrum Milestones are converted into different features/goals we need to implement
2. Every feature is assigned to a single person (or very small group)
3. The developer updates their local repositories master brancht `git pull
origin master` to be up to date.
4. The developer creates a new feature branch `git checkout -b feature/lexer`
5. The developer can now make changes to implement their feature and commit
their changes
6. Whenever the developer things that they have made meaningful progress, they
can push their feature branch to github, so that other project members can take
a look at the progess. `git push origin feature/lexer`
7. When the developer has fully implemented their feature, they can push their
changes to github AND open a pull request. This pull request can contain a short
message about all the changes made and basically asks the team to review the
changes before incorporating them into the master branch.
8. When there are no complaints/questions about the pull request a dedicated
person responsible with maintaing the repository can close the pull request and
merge all changes of the pull request into the master branch.

