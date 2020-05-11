The git commands you enter are against the current branch of the repository whose folder you are currently in.  So if you want to run commands against the `fci/xyz` repo that is stored in `~/git/xyz`, you must change to the `~/git/xyz` folder before running a command.

Unless otherwise noted, run all commands as `ibmadmin`.

---

## Prereqs

If `git` is not already installed, install it:
* On Fyre:  `sudo yum install git`
* On vLaunch:  `sudo ibm-yum.sh install git`
* Works also on windows 10 PCs

---

## Setup

* Create an SSH key with the commands:
    ```
    ssh-keygen -b 1024 -t rsa -C "RSA-1024"
    ssh-add -l
    ```
    * Accept all defaults when running the command.  Do not create a passphrase.
    * The `ssh-keygen` command creates the SSH key files in folder `~/.ssh` with the public key in file `id_rsa.pub`.
    * Windows 10 do not run the `ssh-add -l` command
* Configure GitHub to accept your SSH key for authentication.
    * Login to GitHub.
    * Open your [GitHub Settings](https://github.ibm.com/settings/profile).  This is under your user icon on the banner.
    * Click **SSH and GPG keys**.
    * Click **New SSH key**.
    * For the title, enter something descriptive so you can remember who uses this key.  I recommend using your VM's host name.
    * For the key, paste the contents of file `~/.ssh/id_rsa.pub`.
    * Click **Add SSH key**.
    * Close GitHub.
* Create the `git` folder.  All cloned GitHub repos will be stored to this folder.  This folder name can be anything.
    ```
    mkdir -p ~/git
    ```
* Configure your name and e-mail for the git commands:
    ```
    git config --global user.name "<your-name>"
    git config --global user.email "<your-w3-email>"
    ```
* Reboot the VM.

---

## Troubleshooting

* If the git commands are failing, make sure the ssh files have the correct permissions.  As **ibmadmin**, run the following commands:
    ```
    chmod 600 /home/ibmadmin/.ssh/id_rsa
    chmod 644 /home/ibmadmin/.ssh/id_rsa.pub
    ```

---

## Basic Commands

* `git fetch` - Fetch latest changes from remote repository into local repository.
* `git reset --hard HEAD` - Ignore local changes so a `git pull` will overwrite local changes.  Otherwise, a `git pull` will fail if there are local changes.
* `git pull` - A `git fetch` followed by a `git merge FETCH_HEAD` to merge the changes into the current branch.
* `git branch` - Display information about all local branches; current branch is designated with a `*`.
* `git checkout <branch-name>` - Change local branch.
* `git mv` - Rename a file; can be a folder.
* `git rm` - Delete a file; use _git rm -r_ to delete a folder and its contents.
* `git status` - Display status of unstaged and staged commits in the current branch.
* `git add` - Add unstaged changes to index.  Specify "." to add all currently unstaged changes.
* `git commit` - Commit staged changes.  You will be prompted to enter a comment.
* `git push` - Push committed changes to the remote branch.
* `git clone` - Get a full copy of a git repo.  See example below <br>


---

## Cloning a Repo

    cd ~/git
    git clone git@github.ibm.com:<owner>/<repo>.git

So as an example, to clone the `fci/xyz` repo, the command would be

    git clone git@github.ibm.com:fci/xyz.git

Here is another example: <br>
` git clone git@github.ibm.com:fci/base-docker-zookeeper.git`

---

## Deleting a Local Branch

Before deleting a local branch, use the `git branch` command to make sure the branch you are about to delete is not the current branch.  If it is the current branch, change to another local branch before deleting the original branch.

    git remote prune origin
    git branch -d <branch-name>

---

## Deleting Files in GitHub

    git rm <file>  # use 'git rm -r <project>' to delete a project
    git add -u .
    git commit
    git push

---

## Renaming Files in GitHub

    git mv <old> <new>
    git add .
    git commit
    git push

---

## Renaming a Branch in GitHub

    git branch -m old_branch new_branch        # Rename branch locally
    git push origin :old_branch                # Delete the old branch
    git push --set-upstream origin new_branch  # Push the new branch, set local branch to track the new remote

