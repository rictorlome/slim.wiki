# Schema for slim

## users

| Column Name     | Data Type | Comments                   |         
|-----------------|-----------|----------------------------|
| id              | Integer   | not null primary key       |
| username        | String    | not null indexed unique    |
| email           | String    | not null indexed unique    |
| first_name      | String    | not null                   | 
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
| topic       | string    | optional                            |
| purpose     | string    | optional                            |
| public      | bool      | not null                            |
| creator_id  | integer   | not null indexed foreign key        |

## direct messages

| Column Name | Data Type | Comments                            |
|-------------|-----------|-------------------------------------|
| id          | integer   | not null unique indexed primary key |
| creator_id  | integer   | not null indexed foreign key        |

## messages

| Column Name   | Data Type | Comments                                       |
|---------------|-----------|------------------------------------------------|
| id            | integer   | not null unique indexed primary key            |
| body          | text      | not null                                       |
| poster_id     | integer   | not null indexed foreign key                   |
| container_id  | integer   | not null indexed foreign key polymorphic       |
| container_type| string    | not null (dm or channel)                       |

## dm join table

| Column Name | Data Type | Comments                     |
|-------------|-----------|------------------------------|
| dm_id  | integer   | not null indexed foreign key |
| user_id     | integer   | not null indexed foreign key |

## channel join table

| Column Name | Data Type | Comments                     |
|-------------|-----------|------------------------------|
| channel_id  | integer   | not null indexed foreign key |
| user_id     | integer   | not null indexed foreign key |






