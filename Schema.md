## Users
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| username      | string      | not null, indexed, unique |
| session_token | string      | not null, indexed, unique |
| password      | string      | not null                  |
| about-me      | string      | optional                  |
| photoId       | integer     | not null, indexed, unique |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

User has_many photos (photoId)

## Photos
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| location      | string      | not null, indexed, unique |
| commentId     | integer     | not null, indexed, unique |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

Photo has_many comments (commentId)


## Comments

| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| content       | string      | not null                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |