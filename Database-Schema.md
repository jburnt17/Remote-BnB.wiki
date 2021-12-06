# users
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, foreign key |
| userName      | varchar   | not null              |
| email         | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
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

