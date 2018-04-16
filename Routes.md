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
    - PATCH api/projects/:projectId - edit/update project
    - DELETE api/projects/:projectId - delete a project
  - rewards
    - GET api/projects/:projectId/rewards
    - POST api/projects/:projectId/rewards
    - PATCH api/projects/:projectId/rewards/:rewardId
    - DELETE api/projects/:projectId/reward/:rewardId