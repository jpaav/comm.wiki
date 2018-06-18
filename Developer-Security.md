This project was designed with security in mind. It has, however, not been pen tested by anyone knowledgeable in the field. A few quick ways in which this project accomplishes the goal of information security:

* Uses Django's build in frameworks
  * AbstractUser
  * Sessions
  * Login system
  * Many more behind the scenes
* Email verification for new users
* Link generation to join organizations
  * Only available to owner
  * One time use only
  * Expires in 7 days
  * Unique link made by hashing timestamp
  * Part of Django framework, also used in Email Verification
* After joining an organization, users must be approved by the owner
  * Prior to this users have no access to organization information or logs
* If user is not logged on, only the login page is accessible
* Some pages are limited to only owner access (ie resident and tag management and the join url generator)
* _Future feature: Organization owner will be able to unapprove members and revoke access and easily reinstate it_
* Production server hosted on [Heroku](https://comm-web.herokuapp.com)
  * Secret Key and Email Passwords are environment variables
  * All of Heroku's built in [security features](https://www.heroku.com/policy/security)
