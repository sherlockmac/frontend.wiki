# Git Overview

## How to get it
- **Windows**
Download the latest Git for Windows installer from [Windows Link](https://git-scm.com/download/win)
- **macOS**
Git is often pre-installed on macOS. To check, open Terminal and type ```git --version```. If it's not installed, you can download it from the App Store or using a package manager like [Homebrew](https://brew.sh/).
- **Linux**
Git is typically included in most Linux distributions. To check, open a terminal and type ```git --version```. If it's not installed, you can install it using your distribution's package manager (e.g., ```sudo apt install git``` on Ubuntu).

## Get help
```bash
git help
```

## Create a new repository
First get to the directory you want to create the repository in using the ```cd``` command (**c**hange **d**irectory) to change to the directory.
```bash
cd /Users/your-username/your-repo
```
You can check which directory you're in using ```pwd``` command (**p**rint **w**orking **d**irectory).
```bash
pwd
```
To initialize your repository you can use the ```init``` argument.
```bash
git init
```

## Stage changes
```bash
git add [*]
```
```*``` can be the file, a folder, or if you want to add all you can use ```.``` or if you want all the files and directories under another dictory you can use ```git add \path\to\folder\* ```.

## Commit changes
```bash
git commit -m "Message"
```
This will commit the sataged changes with the ```Message```. If you want to use the default editor to write your message you can use:
```bash
git commit -a
```

## Check the status
You can always check the current status of git using the following command:
```bash
git status
```

## Branches
### Create a new Branch
```bash
git branch <name>
```
### Switch to a branch
```bash
git checkout <name>
```
### List local branches
```bash
git branch
```
### Change the name of current branch
```bash
git branch -M <new-name>
```
### Delete a branch
```bash
git branch -D <name>
```

## Merge
You can merge branches using the following command:
```bash
git merge <current_branch> <branch>
```
You can omit the ```current_branch``` if you are already there. For example if you are in ```main``` and want to merge ```work``` you can write the following command if you are currently in the main branch:
```bash
git merge work
```

## Working with remote
### Add a remote
```bash
git remote add <name> <remote_url>
```
By convention the remote name is ```origin```.
### Push to remote
```bash
git push -u <remote> <branch>
```
For example this branch is ```lesson-git``` if we want to push it to our remote repo we can use:
```bash
git push -u origin lesson-git
```
### List remotes
```bash
git remote
```
### Fetch changes from remote
Fetch changes from the remote repository without merging
```bash
git fetch <remote>
```
If you don't provide the remote name it will use the default remote.
### Pull changes from remote
Fetch and merge changes from the remote repository
```bash
git pull <remote> <branch>
```

### Clone a remote repo
```bash
git clone <remote_url>
```

## More Information
### Ignore files or folders
If you want git to ignore tracking a folder or a file you can add them to the ```.gitignore``` file. This is usually the ```.env``` file.
### Undo changes
```bash
git revert [commit-hash]
```
This will create a new commit that undoes the changes from the specified commit.
```bash
git reset
```

## Cloning all remote branches
To clone a Git repository with all its branches, you can use the following command:
```bash
git clone --mirror <repository-url>
```
This command creates a bare clone of the repository, including all branches and tags. However, if you want a working directory (with all branches accessible), you can use:
- First, clone the repository normally:
```bash
git clone <repository-url>
```
- Change into the cloned directory:
```bash
cd <repository-name>
```
- Fetch all branches:
```bash
git fetch --all
```
- Optionally, you can check out a specific branch if needed:
```bash
git checkout <branch-name>
```
Now you have a local copy of the repository with all its branches available. You can list all branches using:
```bash
git branch -a
```
This will show both local and remote branches.

## Get Branches in a forked repo

### Setting Up the Remote

Before you can access branches from the original repository, you need to set up the remote connection:

1. List your current remotes:

```
git remote -v
```

2. Add the original repository as an upstream remote:

```
git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git
```

Verify the new upstream repository:

```
git remote -v
```

You should now see both `origin` (your fork) and `upstream` (original repo) listed [5].

### Fetching New Branches

To get branches from the original repository:

1. Fetch the latest changes from the upstream repository:

```
git fetch upstream
```

This will download all the branches from the upstream repository without merging them into your current branch [5].

### Accessing New Branches

Now you can view and switch to the new branches:

1. List all branches, including the newly fetched ones:

```
git branch -a
```

2. To check out a new branch:

```
git checkout -b newbranchname upstream/newbranchname
```

Or simply:

```
git checkout newbranchname
```

If you've already checked out a local branch, you can switch to the upstream branch:

```
git checkout --track upstream/newbranchname
```

### Pushing Local Branches to Your Fork

If you want to push the new branch to your fork:

1. Make sure you're on the branch you want to push:

```
git checkout newbranchname
```

2. Push the branch to your fork:

```
git push origin newbranchname
```

### Key Points to Consider

- Always fetch before checking out a new branch to ensure you have the latest information.
- You can track multiple upstream branches simultaneously.
- Remember that your fork's default branch might not match the original repository's default branch.

### Best Practices

- Regularly sync your fork with the upstream repository to keep it up-to-date.
- When contributing back to the original repository, create a pull request from your fork to the upstream repository.
- Use meaningful names for your branches to easily identify their purpose.

By following these steps, you'll be able to access and work with branches from both your fork and the original repository.
