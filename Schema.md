users

| Column Name     | Data Type | Comments                   |         
|-----------------|-----------|----------------------------|
| id              | Integer   | "not null primary key"     |
| username        | String    | "not null indexed unique"  |
| email           | String    | "not null indexed unique"  |
| first_name      | String    | "not null "                | 
| profile_img     | String    | optional                   |
| password_digest | String    | not null                   |
| session_token   | String    | "not null indexed unique"  |
| created_at      | Datetime  | not null                   |
| updated_at      | Datetime  | not null                   |


channels

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

direct message

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |