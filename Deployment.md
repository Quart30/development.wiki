# Codeship
[ ![Codeship Status for CSE112-GoldTeam/web-app](https://codeship.com/projects/9df65660-88a3-0132-d13f-02ce2f7c7d8a/status?branch=master)](https://codeship.com/projects/59497)

_used for continues integration and deployment of the app to heroku_
* setup so when a developer pushes to a branch, will run gulp automation scripts and deploy to heroku

### Pipeline for Main Application
_the pipeline that will deploy to dev and prod environments_

**Setup Commands**
* ``npm install`` - used to install all required plugins from the package.json

**Deployment**
_synchronized with gut hub repo master branch, will look for changes then deploy_

* Master
    - deploys master branch to:
[http://heraldcheckin.herokuapp.com](http://heraldcheckin.herokuapp.com)
    - when setting up to deploy to heroku, make sure you are a collaborator (Quart 3.0).  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

**Environment Variables**
* N/A for deployment

# Heroku

_where the application is hosted_

###Currently Setup Heroku environments:

**Herald **
* The environment for the production ready code
* Product comes from github repo and it is updated when new code is pushed to master branch
* Has mongolab addons

### Addons

**Mongolab**
* used to store mongo db
