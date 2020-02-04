# Database schema
## Users
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Server
| id          | integer  | not null, primary key          |
|-------------|----------|--------------------------------|
| server_name | string   | not null, indexed              |
| user_id     | integer  | not null, indexed, foreign key |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

## Channels
| id           | integer  | not null, primary key          |
|--------------|----------|--------------------------------|
| channel_name | string   | not null, indexed              |
| chat         | string   |                                |
| server_id    | integer  | not null, indexed, foreign key |
| created_at   | datetime | not null                       |
| updated_at   | datetime | not null                       |