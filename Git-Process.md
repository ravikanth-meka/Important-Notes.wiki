### Steps for maintaining repository and release process
1. Create branch for feature( with Jira Number) from base branch
2. check in changes to working feature branch
3. Create pull request for base branch (will send this to reviewers to Review, and Reviewers will merge the feature branch to base branch)

### To create patch from latest checkin's,  starting from head
https://makandracards.com/makandra/2521-git-how-to-create-and-apply-patches <br>
git format-patch HEAD~~ 

### To update last commit
- git status <br>
verify if new changes are indexed <br>
if indexed, then those changes will be committed using following commands

- git commit --amend --no-edit <br>
This command is for amendment and without editing the message

- git push origin +feature/\<branch name\> <br>
This command to force push the changes on to feature/\<branch name\>
