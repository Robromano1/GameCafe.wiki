# Database schema
## Users
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| image_url       | string    | not null                  |
| server_id       | integer   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Servers
| id          | integer  | not null, primary key          |
|-------------|----------|--------------------------------|
| server_name | string   | not null, indexed              |
| admin_id    | integer  | not null, indexed, foreign key |
| name        | string   | not null                       |
| description | string   | not null                       |
| server_image| string   | not null                       |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

## Channels
| id           | integer  | not null, primary key          |
|--------------|----------|--------------------------------|
| channel_name | string   | not null, indexed              |
| chat         | string   |                                |
| server_id    | integer  | not null, indexed, foreign key |
| name         | string   | not null                       |
| description  | string   | not null                       |
| created_at   | datetime | not null                       |
| updated_at   | datetime | not null                       |

## Messages
| id         | integer  | not null, primary key          |
|------------|----------|--------------------------------|
| body       | string   | not null                       |
| user_id    | integer  | not null, indexed, foreign key |
| server_id  | integer  | not null, indexed, foreign key |
| channel_id | integer  | not null, indexed, foreign key |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |

## Server_users
| id         | Integer  | not null                       |
|------------|----------|--------------------------------|
| server_id  | Integer  | not null, indexed, foreign key |
| user_id    | integer  | not null, indexed, foreign key |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |