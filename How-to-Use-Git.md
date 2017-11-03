# Installing git
## Mac
1. Installing Xcode on the Mac App Store
2. `xcode-select --install` in terminal
3. Running `git --version` for knowing the version number

# git setup
## Initial setting
set your username and email address
```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

## configure the default text editor
```
$ git config --global core.editor vim
```

push/pull to https git repositories without entering your credentials
```
$ touch ~/.netrc && chmod 600 ~/.netrc

machine github.com
login john
password secret
```

git aliases
```
$ git config --global alias.co checkout
$ git config --global alias.br branch
$ git config --global alias.ci commit
$ git config --global alias.st status
```

checking your settings
```
$ git config --list
```

# git Basic tutorial

## Getting a git repository
Initializing a Repository in an existing directory
```
$ git init
$ echo "# Project Name" >> README.md
$ git add README.md
$ git commit -m "first commit"
$ git remote add origin https://github.com/username/project_name.git
$ git push -u origin master
```

Cloning an Existing Repository
```
$ git clone https://github.com/username/project_name.git
```

## Viewing the project commit history

Powerful option lists
- `-p` option shows the difference infroduces in each commit.
- `--stat` option displays abbreviated stats that prints a list of modified files.
- `--pretty` option changes the log output to formats.

```
$ git log
$ git log -p -2
$ git log --stat // *
$ git log --pretty=oneline
$ git log --pretty=format:"%h - %an, %ar : %s" // *
$ git log --pretty=format:"%h %s" --graph
$ git log --since=2.weeks
$ git log --until=2.weeks
$ git log --author=kazu
$ git log --grep=search_commit_word
$ git log -Ssearch_all_words // *
```

> `*` I often use command

you use git alias make simpler, easier like below.

```
$ git config --global alias.one 'log --pretty=format:"%h - %an, %ar : %s"'
$ git config --global alias.graph 'log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all'
```

## Undoing things

Commit again for containing your staging area and change your commit message
```
$ git commit --amend
```

Unastaging a staged file
```
$ git reset HEAD README.md
```

Unmodify  a modified file revert it back to what it looked like when you last commited.
```
$ git checkout -- README.md
```

> NOTE
> Anything that is committed in Git can almost always be recovered. However, anything you lose that was never committed is likely never to be seen again.

## Know about remotes

You know the URLs that git has stored for the shortname to be used when reading and writing to remote.
```
$ git remote -v
origin  https://github.com/schacon/ticgit (fetch)
origin  https://github.com/schacon/ticgit (push)
```

adding a new remote repository
```
$ git remote add pb https://github.com/paulboone/ticgit
$ git remote -v
origin  https://github.com/schacon/ticgit (fetch)
origin  https://github.com/schacon/ticgit (push)
pb  https://github.com/paulboone/ticgit (fetch)
pb  https://github.com/paulboone/ticgit (push)
```

fetching and pulling from remotes

fetch all the data from remote project that you dont have yet.
```
$ git fetch [remote-name]
```

automatically fetch and then merge that remote branch into your current branch.
```
$ git pull
```

pushing to your remotes
```
$ git push [remote-name] [branch-name]
$ git push origin head
```

see more information about a particular remote
```
$ git remote show origin
```

# the other useful tools
- [tig](https://github.com/jonas/tig)
- [hub](https://github.com/github/hubs)
- [source tree](https://ja.atlassian.com/software/sourcetree)