# Schema for slim

## users

| Column Name     | Data Type | Comments                   |         
|-----------------|-----------|----------------------------|
| id              | integer   | not null primary key       |
| status | string | optional |
| username        | string    | not null indexed unique    |
| profile_img     | string    | optional                   |
| password_digest | string    | not null                   |
| session_token   | string    | not null indexed unique    |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |


## channels

| Column Name | Data Type | Comments                            |
|-------------|-----------|-------------------------------------|
| id          | integer   | not null unique indexed primary key |
| title       | string    | not null unique indexed             |
| isDm | bool | not null |
| public      | bool      | not null                            |
| creator_id  | integer   | not null indexed foreign key        |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

## messages

| Column Name   | Data Type | Comments                                       |
|---------------|-----------|------------------------------------------------|
| id            | integer   | not null unique indexed primary key            |
| body          | text      | not null                                       |
| poster_id     | integer   | not null indexed foreign key                   |
| channel_id  | integer   | not null indexed foreign key       |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

## participation join table

| Column Name | Data Type | Comments                     |
|-------------|-----------|------------------------------|
| channel_id  | integer   | not null indexed foreign key |
| user_id     | integer   | not null indexed foreign key |







