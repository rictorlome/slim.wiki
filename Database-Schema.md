# Schema for slim

## users

| Column Name     | Data Type | Comments                   |         
|-----------------|-----------|----------------------------|
| id              | Integer   | not null primary key       |
| status | string | optional |
| username        | String    | not null indexed unique    |
| profile_img     | String    | optional                   |
| password_digest | String    | not null                   |
| session_token   | String    | not null indexed unique    |
| created_at      | Datetime  | not null                   |
| updated_at      | Datetime  | not null                   |


## channels

| Column Name | Data Type | Comments                            |
|-------------|-----------|-------------------------------------|
| id          | integer   | not null unique indexed primary key |
| title       | string    | not null unique indexed             |
| isDm | bool | not null |
| public      | bool      | not null                            |
| creator_id  | integer   | not null indexed foreign key        |

## messages

| Column Name   | Data Type | Comments                                       |
|---------------|-----------|------------------------------------------------|
| id            | integer   | not null unique indexed primary key            |
| body          | text      | not null                                       |
| poster_id     | integer   | not null indexed foreign key                   |
| channel_id  | integer   | not null indexed foreign key       |

## participation join table

| Column Name | Data Type | Comments                     |
|-------------|-----------|------------------------------|
| channel_id  | integer   | not null indexed foreign key |
| user_id     | integer   | not null indexed foreign key |







