# What is Git?

Git is a version control system. It is a powerful tool that can track changes in files, create snapshots that you can return to when needed (it's almost like having a time machine!), sync files between your local copy and a remote repository. When conflicts arise (for example when two people implement the same feature in their own way and then try to commit the changes to the main repository) Git can also be used to resolve them.
***

## How to install Git?

* Windows (via WinGet): `winget install -e --id Git.Git`

* MacOS (via HomeBrew): `brew install git`

* Debian/Ubuntu: `apt-get install git`

* Conda `conda install git`

More installation info [here](https://git-scm.com/install/).

## How to use Git?

### Most common commands

To start using Git on your local machine, first you need to `init`ialize a repository:
```bash
git init
```
Running this command creates a hidden directory `.git` that stores the configuration and other files required for git to start tracking changes.

***

To tell git which files to start tracking, you need to `add` them to the repository:
```bash
git add file1 file2
```
You can also add all files by specifying a parameter `--all`:
```bash
git add --all
```

***

After adding files you can now make a snapshot of the current state of your repository. Add a message to the commit with `-m` to keep things tidy.
```bash
git commit -m "I just committed some cool files!"
```
If you omit the `-m` flag, a default text editor will open. You can write your message there.

Each commit is assigned its own unique hash, which will be useful later.

***

You can view a `log` that contains a summary of all your previous commits:
```bash
git log --oneline
```
The `--oneline` flag displays only commit hashes and messages. If this flag is ommited, more info will be displayed.
***

Reverting your changes is done by running 
```bash
git revert <commit>
```

If `<commit>` is left blank or set to `HEAD`, the last commit will be reverted.

When N is an integer and `<commit>` is set to `HEAD~N`, it rolls back N commits.

If a commit hash is specified in `<commit>` it will roll back all commits up to and including the specified one.

Reverting causes another commit to be made, and does not delete old commits. This way, even if you revert some changes, they can still be recovered by reverting to a point before a revert was made (revert-ception!).

***

### It's a tree!

How else could it have branches?
Seriously, in some cases you might need to save your progress on the side, not in the main "timeline" for any reason. Then you'll need to create a `branch`:

```bash
git branch new-branch
```

***

You can switch between branches by running
```bash
git checkout new-branch
```

***

You can view available branches by running
```bash
git branch --list
```
The branch you're currently in will be marked with an asterisk.

After switching to a branch you can commit your new changes to it like usual, with `git commit`

***

### Working with remote repositories

When you create a new repository GitHub shows you a little "Quick setup" guide which tells you what commands to run:
```bash
git remote add origin https://github.com/GitHubUser/new-repo.git
git branch -M main
git push -u origin main
```
Those three lines does these functions respectively:
* Links your local repository to a remote one
* Renames the current local branch to "main" to match the name of the remote branch
* Pushes all commits from your local repository to the remote one.

This only needs to be done once. Pushing changes to a remote repository in the future can be done by simply running `git push` since the `main` branch is set as default.

***

### Basic everyday workflow

* Make some changes to files
* Run `git add changed_file1 changed_file2` or `git add --all` if you want to put all changed files into the same commit
* Commit added or "staged" changes with `git commit -m "Commit message"`
* Push your changes to the remote repository with `git push`

***
### More resources

An collection of seasy to understand guides: [W3Schools - Git](https://www.w3schools.com/git/)

A quick visual demonstration of some git commands in action: [Git It? How to use Git and Github](https://www.youtube.com/watch?v=HkdAHXoRtos)