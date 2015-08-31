We use the ‘Vincent Driessen’ [branching model](http://nvie.com/posts/a-successful-git-branching-model/) while developing OpenConext. This model describes a way of using git. [Git-flow](https://github.com/nvie/gitflow) provides high level commands that implement this model.

## The Branching model explained

All OpenConext repositories use the git branching model as described here: http://nvie.com/posts/a-successful-git-branching-model/

If you’re not familiar with this model reading it is highly recommended. Since the article already describes the details quite well only some examples and rules are listed here.

The whole concept relies heavily on branching, some of these branches are permanent others are temporary. To make whole thing work there are some strict rules. If you feel you have to break these rules make sure you know why.

## Permanent branches
### master
Represents the stable version of a project.

* Changed MUST NOT be made directly on this branch
* Changes MUST be merged in only from a release or a hotfix branch

### develop
Represents the development version of a project.

* Changes SHOULD NOT be made directly on this branch
* Exceptions to this rule MAY be really small changes.
* Changes MUST be merged in only from a feature branch

### support
The support/xxx branches are not use in OpenConext.

## Temporary branches
### feature
Represents development of a feature/bugfix

* MUST be named feature/xxx
* SHOULD be used for development of a single issue
* SHOULD have a reference to the issue. E.g.: feature/BACKLOG-123
* MUST be derived from develop.
* MUST be merged back to develop
* MAY be merged back to release/xxx
* SHOULD be made remote when used for more than one day
* MUST be merged back using -no-ff parameter to keep history
* MUST be removed remote when finished


### release
Represents a set of features/bug fixes which should be in the next release.

* MUST be named release/xxx
* MUST be derived from develop
* MUST be merged to master
* MUST be merged to develop
* SHOULD be made remote when used for more than one day
* MUST be removed remote when finished


### hotfix
Represents a bugfix for production code in case a serious issues has to be fixed that cannot wait until the next release.

* MUST be named hotfix/xxx
* SHOULD be used for development of a single issue
* SHOULD have a corresponding to a jira issue i.e.: feature/BACKLOG-123
* MUST be derived from master
* MUST be merged to master
* MUST be merged to develop

## Developing using git

The most important rule: never work directly in the develop branch, always develop in a feature branch. If it takes more than a few hours make the feature branch remote so you can push your commits to github for safekeeping.

### If you  don’t have commit access to the OpenConext repositories on Github (yet)

Everyone is welcome to contribute to the OpenConext projects, however for everyone who’s not a known contributor access to the OpenConext repositories is read only. Please use Github's [pull requests](https://help.github.com/articles/using-pull-requests) to submit your changes.

### Submission guidelines
To increase the chances of your pull request being accepted please do the following:

* Discuss you idea's and plans on the [OpenConext Developers](https://wiki.surfnet.nl/pages/viewpage.action?pageId=14713452) mailing list before you start working, especially for the bigger issues.
* Divide your work logically in issues and submit one issue per pull request.
* Feel free to ask feedback on the list of your work before it is finished.
* Before your work is accepted someone will review your request. Work with him/her to get your work merged.
* Contributions should use the Apache License, Version 2.0

### How to create a pull request:

1. Go to Github https://github.com/OpenConext and select a project (e.g. Mujina)
1. Select "Fork"
1. The clone of the project is now added to your own personal projects
1. Clone this personal project to your dev environment (git clone ....)
1. Make you changes locally
1. Commit the changes locally
1. Push the committed changes to github. Still in your personal project.
1. Send a pull request to the original project

### commit messages
A word about commit messages
* Each commit message must refer to the issue where the changes in the message relate to, example:
  * Github issue tracker: '#123 Foo now supports bar'
  * Github issue tracker of other project: 'repo-name#123 Foo now supports bar'
  * SURFconext JIRA ‘BACKLOG-123 Foo now supports bar’

### rebasing
A word about rebasing
* Only use rebasing on branches no other people work on for example a personal feature branch. Do NOT use it on develop or master.

## Working with Feature Branches
### Testing a feature branch

It is important to run tests for that specific feature branch. Note that all remote branches of the OpenConext repos will be tested automatically.

When development of feature is finished it should be discussed if the feature should be integrated in the next release, if so it can be merged back to develop.

Before merging the feature back to develop it is very important that develop is first merged into the feature to see if the changes are still compatible with the current state of develop. After doing this run all tests first and only then merge back to develop.

### Creating a feature branch
Git-flow example : 

```sh 
git fetch
git flow feature start example-123
```

Git example

```sh
git fetch
git checkout \-b feature/example-123 develop
```

### Making a feature branch remote
Git-flow example

```sh
git flow feature publish example-123
```

Git example

```sh
git push \-u origin feature/example-123
```

### Integrating a feature branch in develop
When integrating do not forget to run tests

Git-flow example

```sh
git-flow feature finish example-123
```

Git example

```sh
git fetch
git merge \--no-ff origin develop
git checkout develop
git merge \--no-ff feature/example-123
git push origin develop
# Optionally remove the remote feature branch
git push \--delete origin feature/example-123
git branch \-d feature/example-123
```

## Working with Hotfix Branches
### Creating a hotfix branch
Git-flow example

```sh
git fetch
git flow hotfix start example-123
```

Git example

```sh
git fetch
git checkout \-b feature/example-123 master
```

### Integrating a hotfix in master
Git-flow example

```sh
git fetch
git-flow hotfix finish example-123
```

Git example

```sh
git fetch
git merge \--no-ff origin master
git checkout master
git merge \--no-ff hotfix/example-123
git push origin master
git branch \-d hotfix/example-123
 
# Optionally remove the remote hotfix branch
git push \--delete origin hotfix/example-123
```

Git example

```sh
git fetch
git checkout \-b feature/example-123 master
```

## Working with Release Branches
### Creating a release
Git flow example

```sh
git fetch
git flow start release 1.0
git publish release/1.0
```

Git example

```sh
git fetch
git checkout \-b release/1.0 develop
git push \-u origin release/1.0
```

### Finishing a release
Git flow example

```sh
git fetch
git release finish 1.0
git push \--delete origin/release/1.0
```

Git example

```sh
git fetch
git checkout development
git merge \--no-ff release/1.0
git push origin development
git checkout master
git merge \--no-ff release/1.0
git push origin master
git tag 1.0.0
git push \--tags origin
git push \--delete origin/release/1.0
git branch \-d origin/release/1.0
```

## Release numbering
Release numbers contain three numbers:

* Major number (years since development started in 2010)
* Minor number (development sprint number of the current year starting with 0)
* Revision number (starting with zero only increased when bug is fixed)

_Example_: Given it is the release of the third sprint of the 2013 the number will be 3.2.0, whenever a hotfix is required before the next release this then result in version 3.2.1

##Creating a release
Creating a release is quite simple thanks to the extensive use of feature branches. Since each feature is developed/tested in it’s own branch until it’s mature enough to be released the changes of unfinished/unstable code finding it’s way into the system is much smaller.

With each new release a number of those features/fixes are being ‘picked’ for release. Sometimes features to be released are grouped by a certain theme like performance of security. This means that even finished features are not always released right away. Keeping changes between releases small helps to make them more manageable.

Creating a release consists of the following steps:

1. Merge the features to be released back to develop
1. Determine the version number in the form of major.minor e.g. 3.2
1. Create a new release branch e.g. named release/3.2 derived from develop
1. Create release notes for the given release.
1. Deploy release to acceptance
1. Do any acceptance tests
1. Do necessary bug fixes (in the release branch)

After the release has been declared accepted it’s ready to be taken into production, this consists of the following steps:

1. Merge release to master
1. Tag master, in case of our example this will be 3.2.0
1. Merge release to develop (to port any bug fixes, release notes etc)
1. Remove release branch

##Further Reading

https://github.com/nvie/gitflow

http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/

http://yakiloo.com/getting-started-git-flow/

http://mislav.uniqpath.com/2010/07/git-tips/

Only the command line Git-flow tool will be described here however there are also various gui tools with integrated git-flow support, amongst others:

[Sourcetree](http://www.sourcetreeapp.com/) (Mac|Windows)