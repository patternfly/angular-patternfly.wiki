## Prerequisites
Install [Git](https://git-scm.com/downloads) locally

Review [Git Tutorial](https://try.github.io/levels/1/challenges/1)

## Clone The Angular-PatternFly repo
This clones/copies the code in the remote ‘master’ branch of the angular-patternfly git repo., locally:
```
mkdir repos
cd repos
git clone git@github.com:patternfly/angular-patternfly.git
cd angular-patternfly
angular-patternfly> ls
bower.json                Gruntfile.js             index.js    src     test
```
This is a copy of the code in angular-patternfly#master branch.
Your local branch is also called 'master'
```
angular-patternfly>git branch
* master
```
```
angular-patternfly>git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working tree clean
```
Wait, what's this `origin` thing?  `origin` is referring to the remote branch which your local `master` branch is tracking against. 
```
git remote -v
origin	git@github.com:patternfly/angular-patternfly.git (fetch)
origin	git@github.com:patternfly/angular-patternfly.git (push)
```
Basically, when git status says `Your branch is up-to-date with 'origin/master'` it means "Your [local] branch is up-to-date with [the remote branch `git@github.com:patternfly/angular-patternfly.git`]".  In the next section, we'll create a dev branch, make some code changes, and push those changes up to your remote forked (copy of) the angular-patternfly repo.

## Making Changes
At this point you have a local angular-patternfly repo which is tracked/backed by the remote/origin angular-patternfly repo.   First, you want to make sure your local 'master' branch is up-to-date with the remote master.  We do that in two steps:

1. `git fetch origin`   -this will just get the latest metadata from origin/master, does not affect your local branch.
2. `git rebase origin/master`  -this will affect your local branch.  Basically and new commits you have done in this local branch will be put ontop of whatever the latest is in origin/master.

### Fork The Angular-PatternFly repo

Fork'ing a repo. makes a remote copy of a repo., kind of your remote, online copy/sandbox of the original repo.   This is different from Cloning a repo., which also creates a copy, but that copy is downloaded to your local machine, whereas Forking a repo., creates a remote/online copy in GitHub.

Goto https://github.com/patternfly/angular-patternfly and click on the Fork button:

![image](https://user-images.githubusercontent.com/12733153/36499398-19cc9e84-170f-11e8-806c-c446fd6435c8.png)

On the next screen choose your github username to create the fork under.   Once the fork is done, you should see your forked repo.  It's title will be '<your-github-username>/angular-patternfly....forked from patternfly/angular-patternfly.

## Review a Developer’s Code

To run/review a developers code for a PR they created you’ll need to first add their forked a-pf repo
