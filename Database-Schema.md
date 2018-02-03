(All tables include created_at and updated_at fields as shown in the Users table)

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

# Categories

| col-name         | data type |      details               |
| ---------------- | --------- | -------------------------- |
| id               | integer   | not null, primary key      |
| name             | string    | not null, unique           |

# Projects

| col-name         | data type |      details                     |
| ---------------- | --------- | -------------------------------- |
| id               | integer   | not null, primary key            |
| title            | string    | not null                         |
| short_blurb      | text      | not null                         |
| description      | text      | not null                         |
| funding_amount   | integer   | not null                         |
| funding_end_date | datetime  | not null                         |
| image_url        | string    |                                  |
| category_id      | integer   | not null, inclusion, foreign-key |
| user_id          | integer   | not null, foreign-key            |

category_id references Category table, user_id references Users table

# Backings

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| user_id         | integer   | not null, foreign-key      |
| reward_id       | integer   | not null, foreign-key      |

user_id references users
reward_id references rewards

# User Backings

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| backing_id      | integer   | not null, foreign-key      |

backings_id references backings

# User Rewards

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| reward_id       | integer   | not null, foreign-key      |

reward_id references rewards

# Rewards

| col-name        | data type |      details                                         |
| --------------- | --------- | ---------------------------------------------------- |
| id              | integer   | not null, primary key                                |
| amount          | integer   | not null, unique in combination with each project_id |
| description     | text      |                                                      |
| reward          | string    | not null                                             |
| project_id      | integer   | not null, foreign-key                                |

project_id references projects

# Associations

Category
* has many projects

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