[[https://github.com/afarahmand/kicks/blob/master/Wireframes/Home%20Page.jpg]]
Home Page

[[https://github.com/afarahmand/kicks/blob/master/Wireframes/New_project_page.jpg]]
New Project Page

[[https://github.com/afarahmand/kicks/blob/master/Wireframes/New_reward_page.jpg]]
New Reward Page

[[https://github.com/afarahmand/kicks/blob/master/Wireframes/Sign_up_page.jpg]]
Sign Up Page

[[https://github.com/afarahmand/kicks/blob/master/Wireframes/Sign_in_page.jpg]]
Sign In Page


- Home page
  - project index container (state: subset of each project's info)
  - project index component
    - project index item component
- Sign Up\In page (done)
  - session container (state: session, errors of session\user form)
  - session\user form component
- New Project page (done)
  - project container (state: errors.projectForm)
  - project form component
- New Reward page
  - reward container (state: errors.rewardForm)
  - reward form component
- Project show page
  - project show page container (state: project's backings, project, project's rewards, user's backing ids)
  - project show page component
    - project show component (props: project)
    - reward index component (props: project's rewards)
      - reward index item component (props: a project's reward)
- Search page (no container\Redux, state: searchable portions of projects info)
  - search form
  - project index component (reused)
    - project index item component (reused)
- Discover page (no container, state: searchable portions of projects info)
  - discover form
  - project index component
    - project index item
