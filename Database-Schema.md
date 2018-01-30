Users table
|-------------------------------------------------|
| col-name  | data type |      details               |
|                                                 |
| id       | integer | not null, primary key      |
| created_at | datetime | not null                   |
| updated_at | datetime | not null                   |
| email\username | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| name          | string | not null |


# Users table
-----------
**col-name** | **data type** | **details**
* id; integer; not null, primary key
* created_at; datetime; not null
* updated_at; datetime; not null
* email\username; string not null, indexed, unique
* password_digest; string; not null, 
* session_token; string; not null, unique, indexed
* name; string; not null

- email\username is used for login and cannot be changed after sign-up

# projects table
----------------
* id; integer; unique, not null, indexed
* title; string; not null
* category; string; inclusion in set of available categories, not null
* image_url; string;
* description; text;
* date_of_expiry; datetime; not null
* funding_goal; integer; not null,

# backings table
----------------
* id; integer; primary key, unique, not null
* project_id; integer; foreign-key, not null
* user_id; integer; foreign-key, not null
* amount; integer; not null

# rewards table
---------------
* id; integer; primary key, unique
* project_id; integer; not null, foreign-key
* amount; integer; not null
* description; text;
* reward; string; not null

# categories
------------
* id; integer; primary key, not null, indexed
* name; string; not null, unique

# Associations

User
* has many projects
* has many backings

Projects
* belongs to user
* belongs to category
* has many backings
* has many rewards
* has many backers through backings

Rewards
* belongs to project