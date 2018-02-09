# QUIKSTARTER
[Quikstarter live app](https://quikstarter.herokuapp.com/#/)

Quikstarter is a single-page app made to clone features from kickstarter.com.  It utilizes React\Redux on the frontend and Ruby on Rails on the backend.

![Home Page](https://raw.githubusercontent.com/afarahmand/kicks/master/Wireframes/screenshots/home_page.png)

## Features

### Project Creation
Signed in users are allowed to create projects.  Users not signed in are redirected away to the home page.

![New Project Page1](https://raw.githubusercontent.com/afarahmand/kicks/master/Wireframes/screenshots/new_project_page1.png)

![New Project Page2](https://raw.githubusercontent.com/afarahmand/kicks/master/Wireframes/screenshots/new_project_page2.png)

### Project Update
The new project page and the edit project page share the same project form component.  The component will render blanks fields for a new project and pre-filled fields when updating.  Only the user who created the project is able to update it, other users, whether signed in or not, are redirected away.  The end date of the project cannot be changed after creation.

### Project Show

### Project Deletion

### Discover

### Search