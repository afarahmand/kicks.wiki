# Users

| col-name        | data type     |      details               |
| --------------- | ------------- | -------------------------- |
| id              | integer       | not null, primary key      |
| email           | string        | not null, unique, indexed  |
| password_digest | string        | not null                   |
| session_token   | string        | not null, unique, indexed  |
| name            | string        | not null                   |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

# Projects

| col-name         | data type |      details               |
| ---------------- | --------- | -------------------------- |
| id               | integer   | not null, primary key      |
| title            | string    | not null                   |
| description      | text      | not null                   |
| category         | string    | not null, inclusion        |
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
| user_id         | integer   | not null, foreign-key      |
| reward_id       | integer   | not null, foreign-key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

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
| amount          | integer   | not null, unique in combination with each project_id |
| description     | text      |                                                      |
| reward          | string    | not null                                             |
| project_id      | integer   | not null, foreign-key                                |
| created_at      | datetime  | not null                                             |
| updated_at      | datetime  | not null                                             |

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