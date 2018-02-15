```less
git config --global merge.tool winmerge
git config --global mergetool.winmerge.cmd "\"C:\\Program Files (x86)\\WinMerge\\WinMergeU.exe\" -u -e -dl \"Local\" -dr \"Remote\" \$LOCAL \$REMOTE \$MERGED"
git config --global mergetool.prompt "true"

// how to edit the settings anytime
git config --global --edit
```