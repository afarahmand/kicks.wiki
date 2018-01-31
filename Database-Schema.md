# Users

| col-name        | data type     |      details               |
| --------------- | ------------- | -------------------------- |
| id              | integer       | not null, primary key      |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |
| email\username  | string        | not null, indexed, unique  |
| password_digest | string        | not null                   |
| session_token   | string        | not null, unique, indexed  |
| name            | string        | not null                   |
| backings_id []  | integer array |                            |

- backings_id [] references backings

# Projects

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
| title           | string    | not null                   |
| category        | string    | inclusion, not null        |
| image_url       | string    |                            |
| description     | text      |                            |
| date_of_expiry  | datetime  | not null                   |
| funding_goal    | integer   | not null                   |
| user_id         | integer   | not null, foreign-key      |

user_id references users

# Backings

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
| project_id      | integer   | not null, foreign-key      |
| user_id         | integer   | not null, foreign-key      |
| reward_id       | integer   | not null, foreign-key      |

project_id references projects
user_id references users
reward_id references rewards

# Rewards

| col-name        | data type |      details                                         |
| --------------- | --------- | ---------------------------------------------------- |
| id              | integer   | not null, primary key                                |
| created_at      | datetime  | not null                                             |
| updated_at      | datetime  | not null                                             |
| amount          | integer   | not null, unique in combination with each project_id |
| description     | text      |                                                      |
| reward          | string    | not null                                             |
| project_id      | integer   | not null, foreign-key                                |

project_id references projects

# Associations

User
* has many projects
* has many backings
* has many rewards through backings

Projects
* belongs to user
* belongs to category
* has many backings
* has many rewards
* has many backers through backings

Rewards
* belongs to project