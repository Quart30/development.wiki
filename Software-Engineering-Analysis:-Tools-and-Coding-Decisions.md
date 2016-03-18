# Design Choices:
## Permission Levels for each account (1 = highest, 5 = lowest)
_**1) Our Client (Peter)**_ - Manages who is using this service
* Has access to: Analytics

_**2) Business Owner/IT (Clean Teeth Co.)**_ - Pays Peter money for this service (default account level when signed up)
* Has access to: Payment, Account Settings, Add Employees, Business Settings, Customize Theme, Dashboard, Form Builder, Upload Logo
* Dashboard shows Payment options

_**3) Receptionist of the business (Betty)**_ - Checks in customers and notifies Doctor
* Has access to: Account Settings, Add Employees, Business Settings, Customize Theme, Dashboard, Form Builder, Upload Logo
* Dashboard shows visitor queue

_**4) Employee of the business (Doctor/Therapist)**_ - Attends to the visitor
* Has access to: Account Settings, Dashboard (visitor queue)

_**5) Visitor (Customer of the business)**_ - Pays the business for their service
* Has access to: Check-in Form


## Zero-Day Plan for Technical Writers
Familiarize yourself with the follow technologies:
* REST API design and documentation
* [gulp](http://gulpjs.com/) for build automation to run documentation libraries and deploy generated docs
* Learn about _fork and pull-request_ model for github when contributing. See the [Contributing](#contributing---important) section.

***
##Future Goals

Documentation generation for other code besides the REST API using [jsdoc](http://usejsdoc.org/).