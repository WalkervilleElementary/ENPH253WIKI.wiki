**Git Style**

#### Table of Contents

- [Common Commands](#common-commands)
- [General Workflow](#general-workflow)

# Common Commands

- `git clone $WEBADDRESS`
    - It is possible to clone just a folder and not an entire project
- `git pull $REMOTE $REMOTE_BRANCH:$LOCAL_BRANCH`
    - If the remote branch and the local branch is the same, you don't need the part after the colon
- `git checkout $BRANCH`
    - Creates a new branch with `-b`
    - Automatically track a remote branch if it exists
- `git status`
    - Looks at which files are tracked, deleted, changed ... etc
- `git diff $BRANCH1:$BRANCH2`
    - If nothing no branch is name automatically compare current branch to `origin/Master`
    - If only 1 branch is specified automatically compare current branch to specified branch.
- `git log`
    - Check commit history
- `git add $PATH_TO_FILE`
    - Use `-a` to add everything. Be care not to add unwanted things
- `git config --global user.name "$FULLNAME"` and `git config --global user.email "blah@enph.ubc.ca"`
    - Remove --global if you want these to be dependent on the repository you are in.
- `git commit -m "$MESSAGE"`
    - add `-a` to just add all changes in files currently tracked
    - add `--author="Author Name <email@address.com>"` if you want to change your user
- `git config credential.helper 'cache --timeout=300'`
    - So you don't have to constantly enter your username and password
- `git push $REMOTE $REMOTE_BRANCH:$LOCAL_BRANCH`
    - Similar to `git pull`
    - Add `-u` to create a branch if it does not exist on the remote
    - Add `--force` replace remote with your current branch. **PLEASE PLEASE OH GOD BE CAREFUL**
- `git stash`
    - Revert to last commit and save the changes.
    - Add `list` to show everything you stashed.
    - Add `pop -$INDEX` to get the changes again.
- `git reset --hard`
    - Revert to previous commit
    - Replace `--hard` with a commit hash to go to that commit.
- `git merge`
    - If we are using a PR system, just use the GUI on the website
- `git rebase`
    - Basically reapply the commit from start. Useful things include:
        - `git rebase -i $COMMIT_HASH` condense your commits
        - `git rebase master` reapply your changes on the latest master branch.

# General Workflow

This is how i do things, you guys can change this depending on how you feel.

```
git clone $REPO # or do git pull to update.
git checkout -b branch # make whatever changes i want
git push -u origin branch # go through PR and testing
git rebase -i $MY_FIRST_COMMIT_ON_THIS_BRANCH # make my commit history look nicer
# git rebase master # If i am out of sync with master usually github PR interface will tell you
git push --force origin branch # You need to use --force after a rebase 
# Use the web interface to merge, since this is done through PR, github will tell you if the merge will be sucessful
```