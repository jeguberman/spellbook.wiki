# Mock Schema

## Users

| Column             | Type    | Allow_Null | Details         |
|--------------------|---------|------------|-----------------|
| id                 | integer | false      | primary_key     |
| username           | string  | false      |                 |
| password_digest    | string  | false      |                 |
| email              | string  | true       | unique, indexed |
| session_token      | string  | false      | unique, indexed |
| create_on          | date    | false      |                 |
| last_updated       | date    | false      |                 ||
