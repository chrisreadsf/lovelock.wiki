# Routes

### Frontend
* Home page: '/' and '/home'
    * holds user profile information
    * links to `link` and `talks` pages
* Login page: '/login'
    * handles user login
* Signup page: '/signup'
    * handles user signup
* Link page: '/link'
    * prompts user for location
    * redirects to `talks` page
* Talks page: '/talks'
    * directs each user to turn to point in the direction of the other
    * shows the direction of the user
    * shows the direction of the other user
    * shows cute information (the weather at each location, their distance from one another, what city is halfway between them, etc.) when users are pointing to ('locked on') each other 

### Backend
* '/api/user/login'
    * query to confirm user credentials
* '/api/user/signup'
    * creates new user
* '/api/link'
    * adds session information for a user (please see database schema)
    * creates a new unique identifier and an associated live conversation (please see database schema)
* '/api/talks/$(uniqueAddress}
    * delivers session and cute information
* '/api/talks/$(uniqueAddress}/push-direction'
    * pushes location and user direction data to a live conversation
* '/api/talks/${uniqueAddress}/pull-direction'
    * pulls location and user direction data to a live conversation