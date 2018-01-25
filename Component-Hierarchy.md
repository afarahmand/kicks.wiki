- App
  - Home Page
    - top bar (reusable component)
      - has search input { MVP 3 }
      - top right element (uses *state*)[if signed in, shows clickable globe, otherwise a sign in link]
    - statistics bar(the info shown here will prob only change once a day in the db)
      - today's date (static, no state)
      - total backers (static)
      - funded projects (static)
      - live projects (static)
    - category container(manages *state* of selected category tab, then disseminates state to subcomponents as props)
      - category tabs (receives selected category tab (SCT) as props)
      - category section (displays based on selected category tab, info received via props)
        - picture (changes based on props)
        - project title(props)
        - project user's name(props)
        - project percentage funded(props)
      - noteworthy section
        - tab bar(new & noteworthy, almost there, etc.)(manages *state* of selected tab, receives props of selected tab in the category tabs section)
        - list of noteworthy projects (receives selected tab from tab bar and props from selected category tab)
  { MVP 1 }
  - Sign In page
    - login form of text inputs (username, password) (local state)
  - Sign Up Page
    - name (display name) (state)
    - email (local state)
    - Re-enter email (local state)
    - Password (local state)
    - Re-enter password
  { MVP 1 }

{below sections optional as time allows, not related to an MVP}
    * recommended for you section(static content)
    * we believe quote section(static content)
    * make/100 section (static content)
    * What we're reading section(static)
{optional}
  
  { MVP feature 2 }
  - New Project Page
    - Choose category drop-down box(has local state)
    - project title input text (local state)
    - country of residence drop-down box (local state)
  - Edit your project page
    - Basic(this component receives props to control the circular progress bar as do its 4 siblings)
      - Basic project edit page (has form)
    - Reward
      - Form for entering rewards
    - Profile { MVP 6 }
  { MVP 2 }

  { MVP 4 }
  - Backed projects page
  { MVP 4 }

  { MVP 5 }
  - Discover page
    - top bar (reuse component from home page)
    - category drop down (state)
    - location drop down (state)
    - sort drop down (state)
  - unordered subset of projects based on limitations set by user
  { MVP 5 }

  { MVP 6 }
  - Profile page
    - shows number of backed projects (state)
    - shows date joined (props)
    - shows backed projects (state)
  { MVP 6 }

  { MVP 7 }
  I MAY GET RID OF THIS FEATURE SINCE IT IS SIMILAR TO THE DISCOVERY ONE..
  - Recommended for you page
    - 
  { MVP 7 }