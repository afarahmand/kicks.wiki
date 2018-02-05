Root
  * App
    * Top bar
    * Main page
    * Footer

Top Bar
  * search component
  * session\sign-in button\link\Top Right Element (TRE)

All other components rendered in main page

  * Route /#/
    * Statistics Bar
    * Category Container + Category Index
  
  * Route /#/signin
  * Route /#/signup
    * SessionFormContainer, SessionForm
    * state: errors
  
  * Route /#/projects/new OR
          /#/projects/:id/edit
    * ProjectFormContainer + ProjectForm
    * state: errors
  
  * Route /#/projects/:id
    * ProjectShowContainer + ProjectShow
    * state: projects[:id], user[:id]
  
  * Route /#/projects/:id/addreward
    * RewardFormContainer + RewardForm
    * state: projects[:id]
  
  * Route /#/discover
  * Route /#/discover/recommended
    * ProjectsIndexContainer + ProjectsIndex
    * state: projects