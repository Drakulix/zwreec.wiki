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

## Introduction to Git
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

### Concepts

#### Repository and Working Area
Every normal Git repository consists of two things: The *Working Directory*,
where your files are located, and a hidden `.git` folder inside the Working
Directory, where Git stores its metadata and settings.

```
├── .git/
├── .gitignore
├── Cargo.lock
├── Cargo.toml
├── LICENSE
├── README.md
└── src/
    ├── main
    └── main.rs
```

#### Commit and Staging Area
Whenever you want to save the current state of your files, you tell Git which
files you want to save. Git stores these files in a temporary location, the
Staging Area. When you have added all the files you want to save in this
snapshot, you make a commit. 

Each commit will save all files inside the Staging Area as a directory tree,
together with a timestamp, the author, and a hash over the entire commit. This
hash basically becomes the name and id of this commit and is used to further
reference this specific commit

```
commit 7189a63da34d6e395b01b03fd59e4ff498d3101b
Author: Drakulix <drakulix@portingteam.com>
Date:   Thu Apr 16 17:26:11 2015 +0200

    Initial commit
```

The concept of the Staging Area might be difficult to understand, since most
other VCSs work differently, but it is also one of the best features of Git:
Since you manually select which files are stored in the next commit, it allows
for a more selective workflow. 

#### Branches and Merging
The history of consecutive commits makes up a branch. Every branch is referenced
by a name and the default branch is usually called 'master'. 

```
* c6c5075 (HEAD, master) sc
* 44e8b06 first cargo project
* 1c5d721 only test
* 7189a63 Initial commit
```

In this example you can see that on this branch (master), there are 4 commits.
`HEAD` denotes on which commit the Working Directory is at the moment. You can
create a new branch at any time from the branch you are currently on. When you
do, both branches will share a common history, but once you make a new commit it
will only appear on the branch you are currently working on. This way you can
work on two different features independently or have different branches for the
release and beta version. Git can work with nearly unlimited branches on one
repository.

Merging is the process of copying the commits made on one branch to the branch
you are currently working on. The origin-branch will not be destroyed by that
action. When a file was changed on both branches, Git will try to intelligently
merge both changes, when it is unable to do so, the developer needs to manually
resolve these conflicts.

#### Syncing two Repositories
Git is a distributed VCS, therefore there is not one single server which
distributes changes across all repositories. But Git allows your repository to
fetch changes from another and merge them into yours. This process is called
*pulling*. When you pull, git communicates with the other repository, figures
out what changed on the remote repository, downloads those changes, and tries to
apply them to your branches (by merging them).

The other way to distribute changes is *pushing*, the opposite of pulling.
Pushing uploads the changes from your repository to the remote. To prevent harm,
normal repositories do not allow to be pushed into, only special bare
repositories can be used as a remote while pushing.

#### Github

Github is a social development platform for open source projects of any size. It
is free to use and allow the developers of open source software to publish git
repositories and to collaborate more closely and without needing to set up and
maintain complex software. While Github can be used as a simple web interface to
Git, it also integrates many additional features like issue tracking, dedicated
wiki pages and the fork-pull-workflow, that allows for easy collaboration on
projects without the need to give up control over any part of your project.

##### Pull Requests
Since *pushing* is usually only allowed for a select number of people to prevent
malicious changes to the project, Github implements *Pull Requests*. Instead of
being able to push your changes to the remote repository, you ask the maintainer of the
project to *pull* them from your repository. Pull Requests on Github work like
any other Issue, that means that every Pull Request has comments for discussion
and can be closed without incorporating the changes.

### Git Tutorial

For a full tutorial about Git, I can only recommend [Atlassian's Git
Tutorial](https://www.atlassian.com/git/tutorials/setting-up-a-repository).
Everyone should be familiar with the Sections 'Getting Started' and
'Collaborating > Syncing | Collaborating > Using Branches'.

For a more complete look into Git, you should read the [Pro
Git](http://git-scm.com/book/en/v2) book. It is open source and can be read
online. It is very easy to read, has many examples and pictures and covers
basically every Git topic, beginning with the simple usage of Git and ending
with the low-level structure of the `.git` folder.

## Git Workflow
Git is very flexible and allows for numerous different workflows. The two most
popular workflows on Github are the *Fork and Pull* model and the *Shared
repository model*

*The following three paragraphs are copied from [Github
Help](https://help.github.com/articles/using-pull-requests/).*

### Fork and Pull 
The *fork & pull* model lets anyone fork an existing repository and push changes
to their personal fork without requiring access be granted to the source
repository. The changes must then be pulled into the source repository by the
project maintainer. This model reduces the amount of friction for new
contributors and is popular with open source projects because it allows people
to work independently without upfront coordination.

### Shared repository model
The *shared repository model* is more prevalent with small teams and
organizations collaborating on private projects. Everyone is granted push access
to a single shared repository and topic branches are used to isolate changes.

Pull requests are especially useful in the *fork & pull* model because they
provide a way to notify project maintainers about changes in your fork. However,
they're also useful in the shared repository model where they're used to
initiate code review and general discussion about a set of changes before being
merged into a mainline branch.

### Feature Branchess 
Feature Branches is another workflow for Git which can be combined with either
*Fork and Pull* or the *Shared repository model*.

The basic Idea is, that instead of doing all work on a single branch, you create
a new branch for *every single feature* you want to implement. So, for example,
if you want to implement a new sorting algorithm in your project, you would
first create a new branch named `feature/awesome-sorting-algorithm` and commit
all your work for this algorithm to that branch. When you want to work on
something else, you would then first switch to your `master` branch and create a
new branch named *feature/something-else*. This way, all work you do is
encapsulated and does not affect or pollute your other work.

When you decide, that your feature is finished or at a point where encapsulated
development doesn't make sense anymore (maybe because it now requires other
components which where developed in the mean time) you would simply open a pull
request, so that your colleges can review your changes, test them and then merge
them into the `master` branch.

A thing to note: While you develop on a feature branch, the feature branch and
the master branch will become more and more distinct, as more changes are merged
into the master branch. To keep your feature-branch up to date, you should merge
the master branch into your feature branch (and resolve all possible merge
conflicts). But this also means, that you can decide on your own, when to do
this, and your changes will only be affected by you (and colleges working on the
same feature-branch), not by other developers.


### Full Example Workflow for *zwreec*

#### 1. Cloning this repository
Before you can start working on this project, you need to *clone* it on your pc.
To do that, you change into the working directory of your choice and issue the
following command: 

```
~ $ git clone https://github.com/Drakulix/zwreec.git
Cloning into 'zwreec'...
remote: Counting objects: 17, done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 17 (delta 3), reused 9 (delta 1), pack-reused 0
Unpacking objects: 100% (17/17), done.
Checking connectivity... done.
```

This will create a new folder called `zwreec`, the repository. When cloning a
repo, Git will check out the most recent commit on the master branch.

```
~ $ cd zwreec
~/zwreec $ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
```

`git status` shows us, that we are indeed on branch master (first line), that we
are on the most recent commit (second line), and that none of our files inside
the working directory was changed (third line).

#### 2. Keeping your local repository up to date
To update your local repository with the newest information from Github you can
use the following command:

```
~/zwreec $ git pull --all 
Fetching origin
Already up-to-date.
```

This will update all your local branches (`git pull`) and also download all new
branches (`--all`) that were pushed to the remote repository. Since we just
cloned the repository, no new changes could be downloaded.

#### 3. Working on a Feature Branch
When you want to work on a new feature (e.g. "scrum told you to"), you first
decide if it is reasonable to split this feature into different aspects
(Compiler has Frontend and Backend, Frontend has Lexer and Parser, Lexer has …
usw.) Once you decide how and if you want to split your work, you can create a
new feature branch.

##### 3.1. Creating a new Feature Branch
First, make sure that you are on the master branch and have updated your
repository (see `git status` and Section 2). To create a new branch, you can use
the `git checkout` command:

```
~/zwreec $ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
```
```
~/zwreec $ git checkout -b feature/my-awesome-feature
Switched to a new branch 'feature/my-awesome-feature'
```
```
~/zwreec $ git status
On branch feature/my-awesome-feature
nothing to commit, working directory clean
```

As you can see, `git status` now shows, that we are on a branch called
`feature/my-awesome-feature` and that the working directory is clean. Also you
might notice, that the message about being up-to-date is gone--This branch is
not (yet) on our remote Github repository.

##### 3.2. Making changes

Now you can start making changes to your feature-branch and begin implementing
your feature. You should commit your work as often as possible and reasonable.
That means, every time you make a meaningful change to your project, you should
add and commit them. Meaningful changes can be the addition of new (empty!)
files, or implementing a new function. 

Commits need a message, that should reflect the change this commit is
referencing. These messages should be meaningful and describe exactly what this
commit is doing to the project. For example, a commit that fixes a bug should
have the full description of the bug plus a detailed explanation of how the bug
was fixed. 

The Pro Git Book describes [Commit
Guidelines](http://git-scm.com/book/ch5-2.html#Commit-Guidelines) that everyone
using Git should follow to make commits. The most important point outlined in
that chapter are:

* Check and test your work before commiting
* Make each commit a logically separate changeset--don't code for a whole
  weekend without commiting. Since you select which files you want to commit,
  use this to split up your work.
* Write a quality commit message. Write your commit message in "imperative
  present tense" -- use "Add files", "Fixes a bug", e.g. instead of Added/Fixed.
  Commits describe what is happening, not what happened. Lastly, try to format
your commits in this way:

  ```
Short (50 chars or less) summary of changes

More detailed explanatory text, if necessary.  Wrap it to
about 72 characters or so.  In some contexts, the first
line is treated as the subject of an email and the rest of
the text as the body.  The blank line separating the
summary from the body is critical (unless you omit the body
entirely); tools like rebase can get confused if you run
the two together.

Further paragraphs come after blank lines.

  - Bullet points are okay, too

  - Typically a hyphen or asterisk is used for the bullet,
    preceded by a single space, with blank lines in
    between, but conventions vary here
  ```

Once you have made some changes and verified them, you can add them to the
Staging Area and commit them with the folloging commands:

```
~/zwreec $ git status
On branch feature/my-awesome-feature
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        src/newfile.rs

nothing added to commit but untracked files present (use "git add" to track)
```
```
~/zwreec $ git add src/newfile.rs
~/zwreec $ git status
On branch feature/my-awesome-feature
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   src/newfile.rs
```
```
~/zwreec $ git commit
[feature/my-awesome-feature 48de450] Add source files for awesome feature
 1 file changed, 1 insertion(+)
 create mode 100644 src/newfile.rs
```

`git commit` will open up your default cli editor (for example vim) and ask for
the commit message. Once you save and close the editor, the commit will be
saved. The output of `git commit` shows you again, what exactly happened.


##### Excursion: Test Driven Development
In Test Driven Development, the idea is to write the (Unit)-Tests for your
feature **before** you do any work towards implementing it. That way, a
programmer needs to form a clear mind about what its feature should be doing and
how it should be doing that. While implementing the actual feature, the
programmer can constantly run the tests, to see if their implementation is
getting closer to the asumed goal or not.

Tests (wether or not written before or after implementing the features) should
always be an integral part of any software project, as they allow the team of
developers to see, if their changes to the repository break any part of the
software.

##### 3.3. Updating the Feature Branch
While you are developing on your feature, other members of your team could have
finished theirs and updated the `master` branch. To stay up to date you need to
regularily merge the changes from the master branch into your feature branch, to
see if your changes in some way collide with already approved changes on the
master branch made by colleges. 

To do that, you need to update your local master branch (see also section 2) and
merge the master branch into your feature branch:

```
~/zwreec $ git pull origin master       # Pull the master branch from 'origin'
From https://github.com/Drakulix/zwreec
 * branch            master     -> FETCH_HEAD
Already up-to-date.
```
```
~/zwreec $ git status                   # Check that you are on your feature branch
On branch feature/my-awesome-feature
nothing to commit, working directory clean
```
```
~/zwreec $ git merge master             # Merge master into your feature branch
```

The outcome of `git merge master` depends on what happened on both branches.
Either git can merge all the changes automatically, or the developer will need
to resolve the merge conflicts manually.

**WARNING**: When using feature-branches with Pull Requests you should **never**
manually merge your feature-branch into the master branch! (Neigther should you
need to work on the master branch itself).

##### 3.4. Publishing your branch to Github
To publish your changes on your feature branch to Github, so that your colleges
can review them or work on them, you need to push them.

```
~/zwreec $ git push origin feature/my-awesome-feature
Counting objects: 4, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 360 bytes | 0 bytes/s, done.
Total 4 (delta 1), reused 0 (delta 0)
To https://github.com/Drakulix/zwreec.git
 * [new branch]      feature/my-awesome-feature -> feature/my-awesome-feature
```

Your colleges can now look at the branch on github or pull them using

```
~/zwreec $ git pull origin feature/my-awesome-feature
```

or

```
~/zwreec $ git pull --all
```

**WARNING** Before pushing you should check **all** commits you made and all
files you changed! If, for example, you commited a password *and* pushed it to
Github, it is nearly impossible to make sure to remove it, since it will be
stored not only in the most recent commit, but also in the history! (In theory
you could rewrite the history (commands like `git rebase`), but this will most
definitly break the entire workflow for you and your colleges)

**WARNING** NEVER FORCE PUSH!

##### 3.5. Creating a pull request
When you are finished with your feature branch and want it to be merged into
master, you should create a Pull Request on Github. 

To do that, you can use the guide from
[Github](https://help.github.com/articles/using-pull-requests/)

After that, you and your colleges can review and talk about the changes using
the comments of the pull requests. After that, the pull request can be acepted,
denied or be further updated.


Have fun,
Franz