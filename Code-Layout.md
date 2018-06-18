# Layout
This project consists of 3 active Django [apps](https://docs.djangoproject.com/en/2.0/ref/applications/) written by me: orgs, patientlogs and accounts. Each one handles a different aspect of the project although some tasks are taken care of by builtin Django apps. Prior to explaining each one, some terms will be defined.
## Terms
Org: an object that
User: an object that
Profile: an object that
Log: an object that
Entry: an object that
Tag: an object that
Resident: an object that
member: a User object that has been approved by an Org owner. This User is only a member of the Org that they were approved in.
unapproved: a User object that has requested to join an Org but has not yet been approved. This User has **no** ability to see or manipulate the Org beyond seeing the org name and description.
## Accounts
* _Does not_ handle login/logout which is handled by the auth_view builtin Django app
* Handles user profile
* Handles signup
* Handles activation
  * When a new user clicks the activation link in their email it is handled here
## Org
* Handles Organizations
  * This is an object that keeps track of everything relating to an organization, like a non profit or a business
  * It has a single owner with full control, members with limited control and unapproved users with no control
  * A single site can have multiple orgs
    * the /org/dash/ page shows all the orgs the currently signed up user is a member of, unapproved or otherwise
  * Each org has an information page which displays basic information filled out when the org was created
  * Orgs _cannot_ be created at this time unless you are an admin
* Handles joining organizations
* Handles org Tags
  * Each Tag has a name and a color
  * Once a Tag is created it can be used when creating Entry objects in a Log
* Handles org Residents
  * Each Resident has a name
  * Once a Resident is created it can be used when creating Entry objects in a Log
## Patientlogs