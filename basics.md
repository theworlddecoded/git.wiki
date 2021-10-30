```less
//list them all
git config -l


git init .
//and
git remote add origin https://...repository_name.git
git remote set-url origin git@...repository_name.git

git remote -v

//or
git clone _repo_url_here_ .
//or

git add .
git commit 


// remove commits from github/remote repository
git reset --hard [commit_number_first7_digit]
git rebase -i [commit_number_first7_digit]
git push origin --force


git remote show origin

//will set username
git config --global user.name "your_user_name_here"


//will set email
git config --global user.name "your_user_name_here"

//will show username
git config --global user.email "your@email.here"

//one hour
git config --global credential.helper 'cache --timeout 3600'

//permanent
git config --global credential.helper store


git log --stat --graph -1 --color

//diff between local and repository
git diff HEAD:pages/file.php pages/file.php


//If you want to start your new branch based on a specific commit (not a branch), then you can provide the commit hash as the starting point:
git branch <new-branch> f71ac24d

//To create a new branch that is based on your currently checked out (HEAD) branch, simply use "git branch" with the name of the new branch as the only parameter:
git branch <new-branch>

//If you want to base your new branch on a different existing branch, simply add that branch's name as a starting point:
git branch <new-branch> <base-branch>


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