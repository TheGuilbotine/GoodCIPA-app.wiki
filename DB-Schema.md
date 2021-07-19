![DB Schema Diagram](https://github.com/TheGuilbotine/GoodCIPA-app/blob/main/Another-DB-GoodCIPA.png)

# Database Schema
​
## Users �� 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | string | NOT NULL | |
| email | string | NOT NULL, UNIQUE | |
| hashedPassword | string | NOT NULL | |
| createdAt | timestamp | NOT NULL | |
| updatedAt | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `Breweries`
- hasMany `IPAs`
- hasMany `Checkins`
​
## Checkins 🐔
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| comments | text | NULL | |
| userId | integer | NOT NULL | FK |
| ipaId | integer | NOT NULL | FK |
| createdAt | timestamp | NOT NULL | |
| updatedAt | timestamp | NOT NULL | |
​
### Sequelize Associations
- hasMany `Users`
- hasMany `IPAs`