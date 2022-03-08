# Database Schema

![db_schema](https://user-images.githubusercontent.com/87467157/157141070-2a5d2571-6996-44d6-a4d6-c7138c7fe469.png)

### `users`
| column name | data type     | details          |
|-------------|---------------|------------------|
| id          | int           | pk, not null     |
| userName    | varchar(5,20) | unique, not null |
| bio         | text          |                  |
| image       | varchar       |                  |
| createdAt   | timestamp     | not null         |
| updatedAt   | timestamp     | not null         |