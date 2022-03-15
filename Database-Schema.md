![Database Diagram](https://user-images.githubusercontent.com/88861592/158374893-c31af875-2ec9-4f49-8980-2f995868a46c.png)
# Languages
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| name | varchar | not null |
# Users
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| username | varchar | unique, not null, 16 characters or less |
| email | varchar | unique, not null, 255 characters or less |
| hashed_password | varchar | not null |
| img_url | varchar | |
| country | varchar | not null |
| state | varchar | |
| timezone | varchar | not null |
| intro | text | not null |
| birthday | date | |
| native_language_id | int | foreign key, not null |
| preferred_platform | varchar | |
| online_now | boolean | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* native_language_id references table Languages
# SpokenLanguages
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| user_id | int | foreign key, not null |
| language_id | int | foreign key, not null |
| proficiency_level | varchar | not null |
* user_id references table Users
* language_id references table Languages
# Conversations
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| host_id | int | foreign key, not null |
| guest_id | int | foreign key, not null |
| language_id | int | foreign key, not null |
| start_time | timestamp | not null |
| end_time | timestamp| not null |
| platform | varchar | not null |
| message | text | 255 characters or less |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* host_id references table Users
* guest_id references table Users
* language_id references table Languages
# TimeSlots
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| user_id | int | foreign key, not null |
| start_time | timestamp | not null |
| end_time | timestamp| not null |
| recurring | boolean | not null |
| sunday | boolean | |
| monday | boolean | |
| tuesday | boolean | |
| wednesday | boolean | |
| thursday | boolean | |
| friday | boolean | |
| saturday | boolean | |
* user_id references table Users