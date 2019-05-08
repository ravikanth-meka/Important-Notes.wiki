### Steps for maintaining repository and release process
1. Create branch for feature( with Jira Number) from base branch
2. check in changes to working feature branch
3. Create pull request for base branch (will send this to reviewers to Review, and Reviewers will merge the feature branch to base branch)

### To create patch from latest checkin's,  starting from head
https://makandracards.com/makandra/2521-git-how-to-create-and-apply-patches <br>
git format-patch HEAD~~ 

### If you want to get the difference between two branches, say master and branch-name, use the following command: <br>
git diff master..branch-name

### If you want that same diff in a patch, because patches are handy, just add the output redirect: <br>
git diff master..branch-name > branch-name.patch

### If you need to import that patch into something like Crucible then you'll need to get rid of the a and b prefixes that git adds: <br>
git diff --no-prefix master..branch-name > branch-name.patch

### Create patch from previous commits
git format-patch -x --stdout > patch-ddmmyyy.patch
x -> number of commits

### To update last commit
- git status <br>
verify if new changes are indexed <br>
if indexed, then those changes will be committed using following commands

- git commit --amend --no-edit <br>
This command is for amendment and without editing the message

- git push origin +feature/\<branch name\> <br>
This command to force push the changes on to feature/\<branch name\>


### update branch to include latest release

1) be in branch in local and do Team->Fetch from upstream  ( do hard reset for branch if local branch is out of synch with remote branch) <br>
2) Rebase branch to remote tracking-> select latest release<br>
   2.1) If there are any conflicts, resolve conflicts<br>
   2.2) continue with rebase, <br>
          git rebase --continue<br>
3) git bash -> do git status<br>
4) should not see any differences in status, other than difference commit information.<br>
5) hard push to branch <br>
	git push origin +{branch name} <br>
	e.g.) git push origin +feature/C161233-6675<br>

### commit feature branch to develop/master<br>
Be in develop/master branch, run the merge command with feature branch to merge to develop/master<br>
git merge {branch name} <br>
e.g.)git merge feature/C161233-6675



### Delete latest commit from remote

Be in feature branch, remove the last commit, and then force push the changes<br>
$ git reset --hard HEAD~1

$ git push origin +{branch name}


