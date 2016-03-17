# Git Workflow

<!--- ## The Main Branches
The two main branches are:

1. `master`: The `head` of this branch is production-ready. If we suddenly had to turn in our assignment this is what we would use. Never commit to this.
2. `develop`: The main branch we'll be using. When you want to make a new feature, branch off of this. Never commit directly to this. --->

The main branch is:

`master`: The `head` of this branch is production-ready. If we suddenly had to turn in our assignment this is what we would use. Never commit to this. Commit messages are highly detailed and recorded using Slack integration. 

## Workflow Steps
When developing this is the workflow you'll be using:

[Assuming you are on the master branch]  

1.  `git pull` or `git pull origin/master` to ensure local repo is updated with Github 
2.  `git checkout -b user_branch` to work on local changes 
3.  `git commit -am "User changes" ` - commit local changes before switching to master
4.  `git checkout master` to checkout master branch
5.  repeat step 1 
6.  git merge user_branch 
7.  Fix any merge conflicts 
8.  `git push` or `git push origins/master` to update Github with local changes 
steps to update local branch from master
9.  `git checkout user_branch` switch to local branch
10. `git merge master` merge updated master to local files
repeat step 4-8 to push to github

## Commits
Each commit should reflect a small, isolated change. Avoid having one commit cover an entire feature. For example, if the feature you're working on is user registration you might have the following commits:

1. Added HTML for registration page.
2. Styled registration page.
3. Created API for registering new user.
4. Added Angular controller to handle user registration.

## Using Forks
[The Github Guide](https://help.github.com/articles/fork-a-repo/)