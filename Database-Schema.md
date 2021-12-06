# Schema Design
![schema](https://raw.githubusercontent.com/jburnt17/Remote-BnB/main/frontend/public/data-schema.png)
# users
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userName      | varchar   | not null              |
| email         | varchar   | not null, unique      |
| hashedPassword| varchar   | not null              |
| createdAt     | timestamp | not null              |
| updatedAt     | timestamp | not null              |
# spots
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| address     | varchar   | not null              |
| city        | varchar   | not null              |
| state       | varchar   | not null              |
| country     | varchar   | not null              |
| name        | varchar   | varchar               |
| price       | decimal   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
# bookings
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| startDate   | date      | not null              |
| endDate     | date      | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
# reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key|
| review      | text      | not null              |
| rating      | integer   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
