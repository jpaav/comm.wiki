# Apps
This project consists of 3 active Django [apps](https://docs.djangoproject.com/en/2.0/ref/applications/) written by me: orgs, patientlogs and accounts. Each one handles a different aspect of the project although some tasks are taken care of by builtin Django apps. Prior to explaining each one, some terms will be defined.

## Terms
Org: an object that stores info about and organizations manages permissions

User: an object standardized by DJango that handles all the info about a single User

Profile: an object that holds extra user info not standardized by the User class

Log: an object that holds info about a Log (Entries, name, description, parent organization, location)

Entry: an object that holds information about an entry made in a log (Residents involved, who wrote it (logger), message, tags, parent log, timestamp of creation)

Tag: an object that holds a name and color that can be added to any Entry

Resident: an object that holds a name, room number, timestamp admitted and left from the facility which can be added to 

member: any User object that has been approved by an Org owner. This User is only a member of the Org that they were approved in.

unapproved: any User object that has requested to join an Org but has not yet been approved. This User has **no** ability to see or manipulate the Org beyond seeing the org name and description.

## Flowchart

![Flowchart](https://i.imgur.com/Cs0nXHT.png)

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
* Handles Logs
  * Each Log is tied to an Org but because Logs are such a vital part of the project, they are in the patientlog app instead of the orgs app
  * Orgs can have multiple Logs
  * Each Log has a series of Entry objects tied to it displayed as cards on the left
  * Entries can be expanded to see more details
  * Entries are loaded 100 at a time to keep the page running smoothly
  * Logs can be filtered using tags, residents and the author (logger) of the entry
  * Filters are stored in the URL and are separated by '_' characters and one is put before the first one as well
  * Logs can be ordered by timestamp oldest first or newest first
  * The active filters are displayed above the detail