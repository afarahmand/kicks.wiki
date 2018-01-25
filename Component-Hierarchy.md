- App
  - Home Page
    - top bar (reusable component)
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

{below sections optional as time allows}
    - recommended for you section(static content)
    - we believe quote section(static content)
    - make/100 section (static content)
    - What we're reading section(static)
{optional}
  
  { MVP 2 }
  - New Project Page
    - Choose category drop-down box(has state)
    - project title input text (state)
    - country of residence drop-down box (state)
  - Edit your project page
    - "Add collaborator" circular link at top
    - Basic(this component receives props to control the progress bar as do its 4 siblings)
    - Reward
    - Story
    - Profile
    - Account
  { MVP 2 }

I didn't realize it yesterday but I feel like I am trying to do too much in this project.  I probably need to reduce the amount of material I cloning and just focus on the components that support the MVPs before trying to complete all the sections.