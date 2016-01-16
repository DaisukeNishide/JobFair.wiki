# Development Process

We will use git-flow branching techniques for our development flow.
So when you start to develop your feature, please follow git-flow branching techniques.

## Pre-Condition before your start your feature branch.

### Please initialize git-flow.

    $ git flow init -d

“-d” is a option for git flow initialization, it will automatically set each git-flow branches as default names.

If you cannot initialize your repository as git-flow repository, please follow process below.

    $ git checkout -b master origin/master
    $ git flow init -d

## When you start your feature.

### 1. Please checkout latest "develop" branch from remote repository.

    $ git checkout develop
    $ git pull origin develop

### 2. Please create your "feature" branch to do your task.

    $ git flow feature start issue-{issue_number}

### 3. Please commit your change for each progress.

For example, when you finish to make view, please commit your work.

For example, when you finish to make migration file, please commit it.

Then, when you create plain model file please commit it, and when you finish develop basic model functions please commit it also.

It's better to make each commit with well-grouped and well-organized for each task.

    $ git add . || $ git add 
    $ git commit


### 4. Please "rebase" your "feature" branch to latest "develop" branch.

    $ git checkout develop
    $ git pull origin develop
    $ git checkout feature/{Your feature branch}
    $ git flow feature rebase

If you have any conflicts with latest "develop" branch, please merge it very carefully.

If you cannot understand how you can merge that kind of conflicts, please ask first.

It's difficult to understanding how to solve the conflicts, so it's better to learn from advises.


### 5. Please "publish" or "push" your “feature” branch when you finish your task.

If remote branch don't include {Your feature branch}, please "publish" your “feature” branch for making your “feature” branch in remote branch.

    $ git flow feature publish {Your feature branch}


If remote branch include {Your feature branch}, please “push” your ”feature” branch.

    $ git push origin {Your feature branch}

### 6. Please make "Pull Request" to your senior developers.

Visit Github repository and make "Pull Request" to "develop" branch.

Actually "develop" branch is set to default branch of this repository, so what you should do is only creating the "Pull Request" with writing "title" and "description" for the "Pull Request".