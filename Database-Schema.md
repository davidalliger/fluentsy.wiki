![Database Diagram](https://user-images.githubusercontent.com/88861592/158604212-0f1c5725-0170-46e8-a85f-fea98949b26a.png)
# Users
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| username | varchar | unique, not null, 16 characters or less |
| email | varchar | unique, not null, 255 characters or less |
| hashed_password | varchar | not null |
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
| online_now | boolean | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* user_id references table Users
# Languages
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| user_id | int | foreign key, not null |
| level | varchar | not null |
| native | boolean | not null |
| primary | boolean | not null |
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
| user_deleted | boolean | not null |
| recipient_deleted | boolean | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* sender_id references table Users
* recipient_id references table Users