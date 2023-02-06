# Cloning (first time)
1. Cloning assistant for the first time:
```bash
git clone --recurse-submodules git@github.com:omarzanji/assistant.git
```

# Pulling Changes
1. Pulling latest changes:
```bash
git pull 
```

# Making Changes (Branches)
1. If you make any changes that you would like to commit, checkout a branch and commit changes to this branch:
```bash
git checkout -b yourname/branch-name
```
For example:
```bash
git checkout omar/fixed-database-responses-bug
```
2. Committing changes to your new branch:
```bash
git add .
git commit -m "Write a small description about your changes here."
git push origin yourname/branch-name
```

# Must Know Git Commands
1. See which branch you are on as well as all other local and remote branches:
```bash
git branch
```
2. Switching back to main branch:
```bash
git chekout main
```
3. Switching back to another branch:
```bash
git checkout branchname
```
4. How to force checking out main, over-writing any un-staged changes:
```
git stash
git checkout main
```
5. Reset main to latest discarding all changes you made:
```
git reset --hard HEAD
```
6. How to see log of all commits in current branch:
```bash
git log
```