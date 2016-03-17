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

1. 'git pull' or 'git pull origin/master' to ensure local repo is updated with Github 
2. 'git checkout -b user_branch' to work on local changes 
3. 'git commit -am "User changes" - commit local changes before switching to master
4.  'git checkout master' to checkout master branch
5.  repeat step 1 
6.  git merge user_branch 
7.  Fix any merge conflicts 
8.  'git push' or 'git push origins/master' to update Github with local changes 
steps to update local branch from master
9.  'git checkout user_branch' switch to local branch
10. 'git merge master' merge updated master to local files
repeat step 4-8 to push to github

## Commits
Each commit should reflect a small, isolated change. Avoid having one commit cover an entire feature. For example, if the feature you're working on is user registration you might have the following commits:

1. Added HTML for registration page.
2. Styled registration page.
3. Created API for registering new user.
4. Added Angular controller to handle user registration.

# Working with a partner on branches
Let's say there are two people X and Y working together on a feature branch. Here's what their process would look like to start the new branch:

1. X and Y both make sure they're up to date with Github using `git checkout develop` and then `git pull`
2. X then creates a new feature branch using `git checkout -b branch-name`
3. X pushes the branch to Github using `git push -u origin branch-name`
4. Y gets the new branch info using `git fetch` and then checkouts out the branch with `git checkout -b branch-name origin/branch-name`

Now that they have a shared branch here's how they work on it together:

1. X makes some changes to files.
2. X adds those files using `git add file-name`
3. X commits those files with `git commit -m 'commit messages goes here'`
4. X pushes their changes to Github with `git push origin branch-name`
5. Y gets X's updates with `git pull` and resolves any merge issues (see [here](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/) for help on how to do that)

# Using Forks
[The Github Guide](https://help.github.com/articles/fork-a-repo/)