This page describes how to release version `x.y.z` of Core Hunter. In all commands, `x.y.z` needs to be replaced with the actual version of the release, e.g. `3.2.0`. Note that the commands used require the `git-flow` extension for `git`. To install `git-flow`, follow the instructions provided [here](https://danielkummer.github.io/git-flow-cheatsheet/).

## Initialize `git-flow`

After installing `git-flow`, when using it for the first time within the Core Hunter repository, you need to initialize it using the command

```
git flow init
```

Use the defaults for all prompted settings.

## Create release branch

Create a release branch from `develop` with

```
git flow release start x.y.z
```

The newly created release branch `release/x.y.z` is automatically checked out. Now publish it to GitHub with

```
git flow release publish x.y.z
```

## Prepare release

On the release branch `release/x.y.z.`, remove the `-SNAPSHOT` suffix from the version in all (sub)modules. You can either do this manually, or using the maven versions plugin, with the command

```
mvn versions:set -DremoveSnapshot
```

Check whether all versions have been correctly updated. If you made a mistake, you can revert the changes with

```
mvn versions:revert
```

To accept the changes, and remove backups of the original POM files, run

```
mvn versions:commit
```

Now commit and push the changes to GitHub with

```
git add pom.xml '**/pom.xml'
git commit
git push
```

## Create pull request

On GitHub, create a pull request to merge `release/x.y.z` into `master`.