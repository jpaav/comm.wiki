# Square One
If you open the site and are not logged in, the only pages you will have access to are the login page and the signup page. If you start at the login page, you can login if you have an account or create a new one by clicking the button labeled "Sign Up". If you have an account and can login, [skip to the next section.](https://github.com/jpaav/comm/wiki/_new#organizations-dashboard)

### Signup
Once you signup, you will be asked to confirm your email address by clicking a link in a confirmation email sent to you by the email "comm.messages@gmail.com". Once you have confirmed your account you are ready to login.

### The navigation bar
The bar at the top has three of the most important links as well as a logout button for logged in users.

# Organizations Dashboard
You should automatically be redirected [here](https://comm-web.herokuapp.com/orgs/dash/) after logging in. Here you will see all the organizations you are a member of shown as cards.
![Organization Card](https://i.imgur.com/scoO1Yb.png)

The three buttons on the bottom are for quick navigation. The "Info" button gives more information and links for the organization. The "Logs" button links directly to the Logs of the organization. The "Chats" button currently does not lead anywhere, however, since that feature is still under development.

### Joining an organization
To join an organization two things have to happen. First, the owner of the organization has to give you a special link that can be used once to add a user to the organization. Second, the owner has to approve you from their account. Before you are approved, you will not be able to access any of the organization's information other than its name and description. The small "Approved" badge at the top right of the picture above shows that this User is a full member and can access content. If they had yet to be approved by the organizer it would say "Unapproved" and none of the links would work.

# Organization info page
![Organization Info Page](https://i.imgur.com/UDm8Tcr.png)
The user in the page above is the owner of the organization they are looking at. There is only one owner per organization and they have some tools that no one else other than site administers have access to. They can:
* Approve Users
* Unapprove users
* Remove unapproved users from the page
* Generate a one-time join link
* Management of Tags
  * Creation, deletion, editting

A normal user's page looks very similar, just without the buttons for these features. The members table will show any member every other member's name and email. It will also show the same information of unapproved users. The badges on the left show the status of every user associated with the organization. For the owner, they allow users to be approved, unapproved or removed entirely.
_Note: if you remove a user completely, they will need a new join link in order to be added back_

The Logs button on the right will bring you to the organization's logs. Click [here](https://github.com/jpaav/comm/wiki/_new#logs) to go to that section of the tutorial.

The Residents button will bring you to the Resident management page, which is available to all members to add to and edit. Click [here](https://github.com/jpaav/comm/wiki/_new#residents) to go to that section of the tutorial.

The Tags button will bring you to the Tag management page, which is only available to the owner. Click [here](https://github.com/jpaav/comm/wiki/_new#tags) to go to that section of the tutorial.

The Generate Join Link button will open a dialog with a new one-time-use join link. If you visit it or someone else visits it before the person you wish to have join the organization, you will need to make a new link by refreshing the page.

### Residents
The residents manager is available to all approved members. Here, you can add new residents and edit old ones. **Deleting them all together is an owner only feature.** The new button expands a dialog to create new residents. Once you have a resident, their information can be seen and edited by expanding their card with the arrow icon.

### Tags
The tags manager looks very similar to the residents manager but is **only available to the owner.** This is because tags are designed to be reused many times and giving access to everyone would likely lead to more tags than necessary diluting their usefulness. The cards on which tags are displayed are shaded the same color as the tag itself. To create or edit a tag, you must enter the hexcode color in the color field. Invalid entries will be set to default grey. The new button expands a dialog to create new tags. Once you have a tag, its information can be seen and edited by expanding the card with the arrow icon.

# Logs
If you press the "Logs" button for any organization, it will first pop up a page with a list of all logs. Remember, organization can have one or more logs (or none at all if they are still being set up). The Logs page displays them all as cards with title and description. The arrow will bring you to the individual log's page.

## Entries
All logs are made up of Entries, which are written by members. If you don't have any yet, skip to [this](https://github.com/jpaav/comm/wiki/User-Tutorial#new-entry) section of the tutorial. This image breaks down the different sections of the log page and below it we will go in depth on each of them.

![Log](https://docs.google.com/drawings/d/e/2PACX-1vTpvIkMe7FHoMQpWVNgIIL8T6ox0rNBYr9AsoYtAHusmVFl8aFyNHmJVgmX67abIOprAAX-dzVsF0Xu/pub?w=1433&h=686)

### 1: Main toolbar
The main toolbar houses most of the tools for interacting with the log. From left to right the buttons do the following:
* Create a new Entry
* Go to the organization info page for this log
* Go to the resident manager page for this log
* Toggle opening/closing the filtering panel (click [here](https://github.com/jpaav/comm/wiki/User-Tutorial#filtering) to go to that section of the tutorial)
* Change the sorting method.

### 2: Page navigation
The log page only loads 100 entries at a time. This is to make sure that if you have 10,000 entries built up over the years, the page is not too slow to load or move around because it tries to load all of them at once. The page navigation bar helps you navigate past the first 100 entries. The first button (two arrows to the left) goes to the first 100 entries that were returned given your filter and sorting method. The last button (two arrows to the right) goes to the last 100 entries given your filter and sorting method. The single arrow buttons go page by page, 100 entries at a time. The range in the middle tells exactly which entries you are seeing on your current page.

### 3: Entry cards
Because each page shows 100 entries, they are displayed as cards to condense the information down to the most essential. To get more information, just open the details using the big right hand arrow. You can skip to that section of the tutorial [here](https://github.com/jpaav/comm/wiki/User-Tutorial#5-details). However, more information than you might expect is given to you before you expand the entry.

The first line shows the beginning of the message, although due to space concerns very little of that is visible. The main reason for it is to provide a little context. The second line shows the author of the entry, or the "logger". Their username and full name are both given. Below that is the timestamp for when the entry was submitted. Finally, at the very bottom, the first 6 tags are shown as colors. This means that there is an advantage to having a few, important tags instead of allowing anyone to make a new tag with a new color. If you only have a few tags, users will start to remember their distinct colors and this will give them a bit of a clue of what went on in the entry before they even open it.

### 4: Filter display
The filter display shows all the currently applied filters. Here, you can remove one or all **types** of filter. To remove individual filters you will need to re[filter](https://github.com/jpaav/comm/wiki/User-Tutorial#filtering) from the beginning. The "Clear All" button will remove all types of filter.

_Note: to remove one type of filter you must click the red "x". Clicking anywhere else will have no effect._

### 5: Details
When you expand an entry you will see its details. The information you get here that you cannot see in the card is:
* The titles of all the tags tied to the entry
* All the residents tied to the entry
* The full message

## New Entry
Create a new entry by clicking the ![New Icon](https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/32/edit.png) icon. You will be sent to a form that has a message box, a residents selector and a tag selector. The tag and resident selector work the same way. Control-Click (Command-Click on Mac) each tag or resident you want to be added to the Entry. These will allow others to easily search for the Entries that they are interested in.

## Filtering
![filtering panel](https://i.imgur.com/2m6MxnW.png)

When you click the filter button, this panel will pop up above any entry [details](https://github.com/jpaav/comm/wiki/User-Tutorial#5-details) you have pulled up. Any tags that the organization has will be present as well as any residents. The list of authors, or "loggers" is a list of all members. Clicking any of these will toggle it. The status of the toggle is given by a plus icon that shows up next to a toggled filter.

_Note: All filters currently use "OR" logic. This means that not all of your filters needs to apply to an entry for it to be returned, only one. Also, there is currently no system for excluding entries based on a filter._