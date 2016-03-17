## Overview
```
├── app.js                - The main application
|
├── CONTRIBUTING.md       - Very Important! - Instruction for proper GitHub usage
├── README.md             - README
├── gulpfile.js           - Automation scripts for build, deploy, testing, 
|                           auto-documentation generation
├── package.json          - App dependencies 
|
├── public/               - Public static files 
├── config/               - Configuration files 
├── test/                 - Tests 
├── auth/                 - Authentication library
├── view/                 - Views
└── routes/               - App routing for web api
```
## Routing Structure
```
├── app.js              - Simply requires('./routes') to get all routes
└── routes              - Folder containing routes
    ├── index.js        - Requires all routes from the webapp and api folder
    ├── webapp          - Folder containing routes for web app
    │   ├── business          
    │   └── auth        
    ├── webapi          - Routes for the web app API
    └── api             - Routes for REST API
        ├── auth        
        ├── form        
        ├── appointment 
        ├── employee 
        ├── signature
        └── business

```
An example component in `routes/business` or `routes/webapi`
```
business  
├── index.js                - Routes
└── appointment.js          - Back end api for making appointments
```