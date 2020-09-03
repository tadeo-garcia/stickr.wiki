## Users
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| username      | string      | not null, indexed, unique |
| session_token | string      | not null, indexed, unique |
| password      | string      | not null                  |
| about-me      | string      | optional                  |
| photoId       | string      |                           | 
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

User has_many photos (foreignKey userId)

## Photos
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| description   | string      | not null, indexed,        |
| url           | string      | not null, indexed,        |
| userId        | integer     | not null, indexed,        |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

Photos belongs_to users (foreignKey userId)