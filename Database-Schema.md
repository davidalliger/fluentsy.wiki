![Database Diagram](https://user-images.githubusercontent.com/88861592/158502082-dc9fb60c-2ce9-46c8-88a2-7778bae0bcf5.png)
# Users
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| username | varchar | unique, not null, 16 characters or less |
| email | varchar | unique, not null, 255 characters or less |
| hashed_password | varchar | not null |
# Languages
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| name | varchar | not null |
# Profiles
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| user_id | int | foreign key, not null |
| img_url | varchar | |
| country | varchar | not null |
| state | varchar | |
| timezone | varchar | not null |
| intro | text | not null |
| birthday | date | |
| native_language_id | int | foreign key, not null |
| online_now | boolean | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* user_id references table Users
* native_language_id references table Languages
# SpokenLanguages
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| user_id | int | foreign key, not null |
| language_id | int | foreign key, not null |
| level | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* user_id references table Users
* language_id references table Languages
# Messages
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| sender_id | int | foreign key, not null |
| recipient_id | int | foreign key, not null |
| content | text | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* sender_id references table Users
* recipient_id references table Users