# Features

* Login/Logout
* Signup
* Automatic Location Data Sharing
* Manually Input Location Data Sharing
* Link Two Users Through A Unique URL
* Turning Instructions
* Lock Mode (Cute Location Information)

For an overview of what's happening on each page (signup, login, home, link, talk), please see the Routes wikipage.

## Login, Logout, Signup

### Login/Logout

- Button to login and logout of user profile
- Button flips between login and logout depending on the user's state

### Signup

- Form to create a user profile with name, email, phone number, and profile picture

## Location

### Automatic

- On the link page, user is asked to share their location. If the user agrees, location data is pulled and stored for later use

### Manual

- On the link page, if the user declines to share their location or if the program otherwise fails, we present the user to manually input their GPS location data
- We provide short instructions for how to get this GPS location data

## Link

### URL

- User may create a talk-url, a uniquely generated url, by going to the webpage '/talks'
    - This link may be shared with another user in order to link the two in one conversation
- Two users visiting the url will be linked as part of a 'live conversation' with the same unique identified as the uniquely generated url

## Turn

### Compasses

- When linked, creates a large and a small compass, representing the direction of each linked user
    - This direction will be updated rapdily
- Each user will push at a rapid interval their directional-data
- Each user will pull at a rapid interval the other users directional-data

### Turn

- A left or right arrow will indicate the direction the user should turn in in order to align with the linked user
- The distance of each user from one another will be displayed

## Lock

### Lock Mode (Cute Information)

- Two users pointing toward each other (a 'lock') will trigger lock mode
- Lock mode dissolves the compasses and reveals instead cute information about each user and their location. The information includes:
    * Weather at each location
    * Two users' distance from one another
    * What city is halfway between them