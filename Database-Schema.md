## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| email        | string    | not null, unique      |
| username        | string    | not null, unique      |
| firstName        | string    | not null      |
| lastName        | string    | not null      |
| hashedPassword | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |