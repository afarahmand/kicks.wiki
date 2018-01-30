# Users

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
| email\username  | string    | not null, indexed, unique  |
| password_digest | string    | not null                   |
| session_token   | string    | not null, unique, indexed  |
| name            | string    | not null                   |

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

# Backings

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
| project_id      | integer   | not null, foreign-key      |
| user_id         | integer   | not null, foreign-key      |
| reward_id       | integer   | not null, foreign-key      |

# Rewards

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
| amount          | integer   | not null                   |
| description     | text      |                            |
| reward          | string    | not null                   |

# Rewards

| col-name        | data type |      details               |
| --------------- | --------- | -------------------------- |
| id              | integer   | not null, primary key      |
| name            | string    | not null, unique           |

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