# Schema Design
![schema](https://raw.githubusercontent.com/jburnt17/Remote-BnB/main/frontend/public/db-schema.png)
# users
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, foreign key |
| userName      | varchar   | not null              |
| email         | varchar   | not null, unique      |
| hashedPassword| varchar  | not null             |
| createdAt     | timestamp | not null              |
| updatedAt     | timestamp | not null              |
# spots
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, foreign key |
| userId      | integer   | not null              |
| address     | varchar   | not null              |
| city        | varchar   | not null              |
| state       | varchar   | not null              |
| country     | varchar   | not null              |
| lat         | decimal   | none                  |
| lng         | decimal   | none                  |
| name        | varchar   | varchar               |
| price       | decimal   | decimal               |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
# bookings
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, foreign key |
| spotId      | integer   | not null              |
| userId      | integer   | not null              |
| startDate   | date      | not null              |
| endDate     | date      | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
# reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, foreign key |
| spotId      | integer   | not null              |
| userId      | integer   | not null              |
| review      | text      | not null              |
| rating      | integer   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
