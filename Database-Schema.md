# Database Schema

![db_schema](https://user-images.githubusercontent.com/87467157/157141070-2a5d2571-6996-44d6-a4d6-c7138c7fe469.png)

### `User`
| column name | data type     | details          |
|-------------|---------------|------------------|
| id          | int           | pk, not null     |
| userName    | varchar(5,20) | unique, not null |
| bio         | text          |                  |
| image       | varchar       |                  |
| createdAt   | timestamp     | not null         |
| updatedAt   | timestamp     | not null         |

### `Record`
| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | int          | pk, not null |
| title       | varchar(255) | not null     |
| description | text         | not null     |
| userId      | int          | not null     |
| createdAt   | timestamp    | not null     |
| updatedAt   | timestamp    | not null     |

### `Comment`
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | int       | pk, not null |
| description | text      | not null     |
| userId      | int       | not null     |
| recordId    | int       | not null     |
| createdAt   | timestamp | not null     |
| updatedAt   | timestamp | not null     |

### `Applaud`
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | int       | pk, not null |
| userId      | int       | not null     |
| recordId    | int       | not null     |
| createdAt   | timestamp | not null     |
| updatedAt   | timestamp | not null     |