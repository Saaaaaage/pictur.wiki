# Database Schema

## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## posts

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| description | text      |                                |
| storage_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## active_storage_blobs???

## active_storage_attachments???

## votes

| column name  | data type | details                                  |
|--------------|-----------|------------------------------------------|
| id           | integer   | not null, primary key                    |
| user_id      | integer   | not null, indexed, foreign key           |
| votable_id   | integer   | not null, indexed, composite foreign key |
| votable_type | string    | not null, indexed, composite foreign key |
| value        | integer   | not null                                 |
| created_at   | datetime  | not null                                 |
| updated_at   | datetime  | not null                                 |

## tags

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## post_tags

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| post_id     | integer   | not null, indexed, foreign key |
| tag_id      | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |