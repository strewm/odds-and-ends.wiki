![QuickDBD-export (2)](https://user-images.githubusercontent.com/90893496/152071661-5042778b-9ba0-4cfa-a522-0686b78b153d.png)
<img width="820" alt="odds-ends-db" src="https://user-images.githubusercontent.com/88953247/153980959-9ce1d533-2926-4458-bb32-29037ec4232f.png">
### `Users`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| username      | varchar   | not null, unique          |
| firstName      | varchar   | not null          |
| lastName      | varchar   | not null          |
| email      | varchar   | not null, unique          |
| biography      | varchar   |          |
| hashedPassword      | varchar   | not null                  |
| createdAt    | timestamp | not null                  |
| updatedAt    | timestamp | not null                  |


### `Posts`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| userId       | int       | not null, foreign key     |
| image      | text   |  not null                    |
| caption       | text   |                  |
| createdAt    | timestamp | not null                  |
| updatedAt    | timestamp | not null                  |

* `userId` references `Users` table

### `Comments`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| userId    | int       | not null, foreign key               |
| postId      | int       | not null, foreign key               |
| comment    | text | not null                  |
| edited    | boolean | not null                  |
| createdAt    | timestamp | not null                  |
| updatedAt    | timestamp | not null                  |


* `userId` references `Users` table

* `postId` references `Posts` table

### `Likes`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| userId   | int       | not null, foreign key     |
| postId    | int       | not null, foreign key     |
| createdAt    | timestamp | not null                  |
| updatedAt    | timestamp | not null                  |

* `postId` references `Posts` table

* `userId` references `Users` table

### `Follows`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| followeeId    | int       | not null, foreign key     |
| followerId   | int       | not null, foreign key     |
| createdAt    | timestamp | not null                  |
| updatedAt    | timestamp | not null                  |

* `followeeId` references `Users` table

* `followerId` references `Users` table

## Bonus
### `Messages`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| senderId    | int       | not null, foreign key     |
| recipientId   | int       | not null, foreign key     |
| content   | text       | not null     |
| createdAt    | timestamp | not null                  |
| updatedAt    | timestamp | not null                  |

* `senderId` references `Users` table

* `recipientId` references `Users` table
