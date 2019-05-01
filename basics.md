```less
//list them all
git config -l
//one hour
git config --global credential.helper 'cache --timeout 3600'

//permanent
git config --global credential.helper store

git init .
//or
git clone _repo_url_ .

git remote add origin https://...repository_name.git
git remote set-url origin git@...repository_name.git



git log --stat --graph -1 --color

git remote -v
git remote show origin

//diff between local and repository
git diff HEAD:pages/file.php pages/file.php

// list remote branches
git branch -r 
// list all branches
git branch -a

//To delete a local branch, whether tracking or non-tracking, safely:
git branch -d <branchname>

//To delete a local branch, whether tracking or non-tracking, forcefully:
git branch -D <branchname>

//To delete a remote-tracking branch:
git branch -rd <remote>/<branchname>