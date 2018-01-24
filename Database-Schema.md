# Users table
-----------
**col-name** | **data type** | **details**
* id; integer; not null, primary key
* created_at; datetime; not null
* updated_at; datetime; not null
* email\username; string not null, indexed, unique
* password_digest; string; not null, 
* session_token; string; not null, unique, indexed
* join_date; datetime; not null
* name; string;
* biography; text;
* picture; blob?; 
* location; string
* time_zone; string; inclusion in set of available time zones
* vanity_url; string; unique, indexed

- email\username is used for login and cannot be changed after sign-up
- name is displayed and can be modified as desired by the user

# projects table
----------------
* title; string;
* category; string; inclusion in set of available categories, not null
* country of permanent residence; string; inclusion in, not null
* image; blob?;
* blurb; text;
* subcategory; string; inclusion in;
* project_location; string;
* date_of_expiry; datetime; not null
* funding_goal; integer; not null
* project_collaborators; ....(add more details later)



