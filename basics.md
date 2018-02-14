```less
git remote add origin https://...repository_name.git
git remote set-url origin git@...repository_name.git

//one hour
git config --global credential.helper 'cache --timeout 3600'

//permanent
git config --global credential.helper store

git log --stat --graph -1 --color

git remote -v
git remote show origin

//diff between local and repository
git diff HEAD:pages/file.php pages/file.php