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

## Spells

| Column        | Type    | Allow_Null | Details              |
|---------------|---------|------------|----------------------|
| id            | int     | false      | primary_key          |
| concentration | boolean | false      |                      |
| ritual        | boolean | false      |                      |
| spell_level   | int     | false      | indexed              |
| book_id       | int     | false      | foreign_key          |
| school_id     | int     | false      | foreign_key, indexed |
| components    | string  | true       | limit(3)             |
| range         | string  | false      |                      |
| casting_time  | string  | false      |                      |
| name          | string  | false      | indexed              |
| materials     | string  | true       |                      |
| higher_levels | string  | false      |                      |
| description   | string  | false      |                      |
|               |         |            |                      |
