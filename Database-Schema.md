<img width="820" alt="odds-ends-db" src="https://user-images.githubusercontent.com/88953247/153980959-9ce1d533-2926-4458-bb32-29037ec4232f.png">

### `Users`

| column name     | data type   | details                        |
| ---             | ---         | ---                            |
| id              | int         | not null, primary key          |
| username        | string(50)  | not null, unique               |
| email           | string(100) | not null, unique               |
| profile_picture | text        | not null, default="defaultpic" |
| hashed_password | string      | not null                       |
| createdAt       | datetime    | not null                       |
| updatedAt       | datetime    | not null                       |


### `Postings`

| Column Name   | Data Type     | Details                |
| ------------- | ------------- | -------------          |
| id            | integer       | not null, primary key  | 
| user_id       | integer       | not null, foreign key  |
| address       | string(100)   | not null               |
| city          | string(200)   | not null               |
| state         | string(2)     | not null               |
| zipcode       | string(20)    | not null               |
| name          | string        | not null               |
| caption       | text          | not null               |
| icon          | text          | not null               |
| created-at	| datetime	| not null               |
| updated-at	| datetime	| not null               |

* `user_id` references `Users` table


### `Pickups`

| Column Name   | Data Type     | Details                |
| ------------- | ------------- | -------------          |
| id            | integer       | not null, primary key  | 
| user_id       | integer       | not null, foreign key  |
| posting_id    | integer       | not null, foreign key  |
| date   	| datetime	| not null               |
| created-at	| datetime	| not null               |
| updated-at	| datetime	| not null               |

* `user_id` references `Users` table
* `posting_id` references `Postings` table


### `Saved` (join)

| Column Name   | Data Type     | Details                |
| ------------- | ------------- | -------------          |
| id            | integer       | not null, primary key  | 
| user_id       | integer       | not null, foreign key  |
| posting_id    | integer       | not null, foreign key  |
| created-at	| datetime	| not null               |
| updated-at	| datetime	| not null               |

* `user_id` references `Users` table
* `posting_id` references `Postings` table


