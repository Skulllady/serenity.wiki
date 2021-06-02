# Database Schema
## Visual:
![Database Schema](https://github.com/Skulllady/serenity/blob/main/app/models/database_schema.PNG)

## Markdown Format:

### Users
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| username    | varchar(255) | not null, unique      |
| email       | varchar(255) | not null, unique      |
| hashedPW    | bytea        | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### Accounts
| column          | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | not null, primary key |
| account_number  | varchar(255) | not null              |
| account_name    | varchar(255) | not null              |
| account_type    | varchar(255) | not null              |
| institution     | varchar(255) | not null              |
| balance         | integer      |                       |
| user_id         | integer      |                       |
| createdAt       | timestampz   | not null              |
| updatedAt       | timestampz   | not null              |

### Transactions
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| date        | varchar(255) | not null              |
| transaction | varchar(255) | not null              |
| amount      | integer      | not null              |
| account_id  | integer      | not null              |
| category_id | integer      | not null              |
| createdAt   | timestamps   | not null              |
| updatedAt   | timestamps   | not null              |

### Categories
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| category    | varchar(255) | not null              |
| createdAt   | timestamps   | not null              |
| updatedAt   | timestamps   | not null              |