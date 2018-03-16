# FE
  - /
  - /signin
  - /signup
  - /projects/new
  - /projects/:id
  - /projects/:id/rewards/new
  - /users/:id
  - /discover
  - /search

# BE API
  - backings
    - POST api/projects/:project_id/rewards/:reward_id/backings
  - users
    - GET api/user/:id - user show page info
    - POST api/users - sign up
  - projects
    - GET api/projects - returns relevant projects based on criteria (search\discover\recommended)
    - GET api/projects/:id - return project
    - POST api/projects - create new project
    - PATCH api/projects/:id - edit/update project
    - DELETE api/projects/:id - delete a project
  - rewards
    - POST api/projects/:project_id/rewards - create new reward for a project
    - DELETE api/projects/:project_id/reward/:id - delete a project's reward