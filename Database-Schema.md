## Users

| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | integer   | primary key     |
| email       | string    | indexed, unique |
| handle      | string    |                 |
| name        | string    |                 |
| created_at  | datetime  |                 |
| updated_at  | datetime  |                 |

* A user has tweets, followed user