[DB Diagram](https://github.com/TheGuilbotine/GoodCIPA-app/blob/main/New-DB-GoodCIPA.png)

# Database Schema
​
## Users �� 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | string | NOT NULL | |
| email | string | NOT NULL, UNIQUE | |
| hashedPassword | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `Breweries`
- hasMany `IPAs`
- hasMany `Checkins`
​
## IPAs 🍺🍻 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| userId | integer | NOT NULL | FK |
| breweryId | integer | NOT NULL | FK |
| name | varchar | NOT NULL | |
| imageUrl | varchar | NOT NULL | |
| description | text | NOT NULL | |
| country | varchar | NOT NULL | |
| rating | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `Users`
- belongsTo `Breweries`
- hasMany `Checkins`
​
## Breweries 🏭
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| ownerId | string | NOT NULL | FK |
| title | string | NOT NULL, UNIQUE | |
| country | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `Users`
- hasMany `IPAs`
​
## Checkins 🐔
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| comments | text | NULL | |
| userId | integer | NOT NULL | FK |
| ipaId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- hasMany `Users`
- hasMany `IPAs`