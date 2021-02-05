# Routes

### Frontend
* '/' and '/home' (home page)
    * holds user profile information
    * links to `link` and `talks` pages
* '/login' (login page)
    * handles user login
* '/signup' (signup page)
    * handles user signup
* '/link' (link page)
    * prompts user for compass direction
    * redirects to `talks` page
* '/talks' (talks page)
    * directs each user to turn to point in the direction of the other
    * shows the direction of the user
    * shows the direction of the other user
    * shows cute information (the weather at each location, their distance from one another, what city is halfway between them, etc.) when users are pointing to ('locked on') each other 

### Backend
* '/api/user/login'
    * query to confirm user credentials
* '/api/user/signup'
    * creates new user
* '/api/session'
    * adds session information for a user (please see database schema)
* '/api/link'
    * creates a new unique identifier and an associated live conversation (please see database schema)
* '/api/talks/$(uniqueAddress}
    * delivers session and cute information
* '/api/talks/$(uniqueAddress}/push-direction'
    * pushes location and user direction data to a live conversation
* '/api/talks/${uniqueAddress}/pull-direction'
    * pulls location and user direction data to a live conversation