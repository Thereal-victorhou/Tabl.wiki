# Database Scheme

## Users

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| name           | string        | not null, unique      |
| email          | string        | not null, unique      |
| hashedPassword | string        | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

##  Restaurants

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| name           | string        | not null, unique      |
| location       | string        | not null, unique      |
| phoneNumber    | integer       | unique                |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

## Photos

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| url            | string        | not null              |
| restaurantId   | integer       | not null              |

* restaurantId references Restaurants

## Reviews

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| body           | string        | not null              |
| userId         | integer       | not null              |
| restaurantId   | integer       | not null              |

* userId references Users
* restaurantId references Restaurants

## Ratings

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| rating         | integer       | not null              |
| userId         | integer       | not null              |
| restaurantId   | integer       | not null              |

* userId references Users
* restaurantId references Restaurants

## Categories

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| type           | string        | not null              |

## Restaurant_Categories

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| restaurantId   | integer       | not null              |
| categoryId     | integer       | not null              |

* restaurantId references Restaurants
* categoryId references Categories