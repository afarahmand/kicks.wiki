# Users

| col-name        | data type     |      details               |
| --------------- | ------------- | -------------------------- |
| id              | integer       | not null, primary key      |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |
| email\username  | varchar       | not null, indexed, unique  |
| password_digest | varchar       | not null                   |
| session_token   | varchar       | not null, unique, indexed  |
| name            | varchar       | not null                   |

# Projects

| col-name         | data type |      details               |
| ---------------- | --------- | -------------------------- |
| id               | integer   | not null, primary key      |
| project_title    | varchar   | not null                   |
| description      | text      | not null                   |
| category         | varchar   | not null, inclusion        |
| funding_end_date | datetime  | not null                   |
| funding_goal     | integer   | not null                   |
| user_id          | integer   | not null, foreign-key      |
| created_at       | datetime  | not null                   |
| updated_at       | datetime  | not null                   |

user_id references users

# Backings

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
| user_id         | integer   | not null, foreign-key      |
| reward_id       | integer   | not null, foreign-key      |

user_id references users
reward_id references rewards

# User Backings

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| backing_id      | integer   | not null, foreign-key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

backings_id references backings

# User Rewards

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| reward_id       | integer   | not null, foreign-key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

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