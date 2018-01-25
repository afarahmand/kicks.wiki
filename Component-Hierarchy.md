View skeleton(shows page structure w/o components)
- Home page (path = '/'), includes search feature
  - Sign In page ('login?ref=nav'
    - Sign Up page ('/signup')
  - Start a project ('/learn?ref=nav')
    - Get started (arrive after clicking start a project button) ('/start?ref=learn_top')
      - edit project page (/projects)
  - Backed projects & rewards page (/profile/backings)
  - Discover (/discover/advanced)
  - Profile (/profile)
  - Recommended Projects (/recommendations)
  

- App
  - Main Page
    - top bar (just says Kickstarter and has a link)
    - menu bar (links for explore, start)
      - link to explore(receives language as prop)
      - link to start(receives language as prop)
      - search
      - profile ball (this component shows up on many pages)
    - category container(manages *state* of selected category tab, then disseminates state to subcomponents as props)
      - category tabs (selectable tab affects state)
      - category section (displays based on selected category tab, info received via props)
        - picture (changes based on props)
        - project title(props)
        - project user's name(props)
        - project percentage funded(props)
      - noteworthy section
        - tab bar(new & noteworthy, almost there, etc.)(manages *state* of selected tab, receives props of selected tab)
        - list of noteworthy projects (receives selected tab from tab bar and props from )

    - recommended for you section(static content)
    - we believe quote section(static content)
    - make/100 section (static content)
    - What we're reading section(static)
    - Subscribe newsletter(display changes based on button press, probably state)
    - language drop-down bar(controls state for many above elements with text)
    - currency drop-down(controls state)
  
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