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
    * adds session information (please see database schema) for a user
    * creates a new unique identifier and an associated live conversation (please see database schema)
* '/api/talk/$(uniqueAddress}/push-direction'
    * pushes
* '/api/talk/${uniqueAddress}/pull-direction'
    * 