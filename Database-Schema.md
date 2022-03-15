![Database Diagram](https://user-images.githubusercontent.com/88861592/158299838-26d75b4f-9f4a-44da-8783-94c8c8d6bce8.png)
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
| hashedPassword | varchar | not null |
| displayName | varchar | |
| imageUrl | varchar | |
| country | varchar | not null |
| state | varchar | |
| timezone | varchar | not null |
| intro | text | not null |
| birthday | date | |
| nativeLanguageId | int | foreign key, not null |
| preferredTool | varchar | |
| onlineNow | boolean | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* nativeLanguageId references table Languages
# SpokenLanguages
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| userId | int | foreign key, not null |
| languageId | int | foreign key, not null |
| proficiencyLevel | varchar | not null |
* userId references table Users
* languageId references table Languages
# Conversations
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| hostId | int | foreign key, not null |
| guestId | int | foreign key, not null |
| languageId | int | foreign key, not null |
| startTime | timestamp | not null |
| endTime | timestamp| not null |
| communicationTool | varchar | not null |
| message | text | 255 characters or less |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* hostId references table Users
* guestId references table Users
* languageId references table Languages
# TimeSlots
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| userId | int | foreign key, not null |
| startTime | timestamp | not null |
| endTime | timestamp| not null |
| recurring | boolean | not null |
| sunday | boolean | |
| monday | boolean | |
| tuesday | boolean | |
| wednesday | boolean | |
| thursday | boolean | |
| friday | boolean | |
| saturday | boolean | |
* userId references table Users