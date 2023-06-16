
![image](https://github.com/bergmazz/open_table/assets/106289871/73ed9706-f5cf-4a40-8bb4-b1a7dd905a81)

# Users
| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| firstName       | varchar       |
| lastName        | varchar       |
| email           | varchar unique|
| hashedPassword  | varchar       |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |

* Users can have many favorite restaurants. 
* Users can own many restaurants. 
* Users can have many reservations. 
* Users can have many reviews. 

# Favorites

| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| userId          | integer       |
| restaurantId    | integer       |

* Each restaurant can be favorited by many users.
* Each user can have many favorite restaurants. 
* Foreign Keys:
    - "Favorites"."userId" references "Users"."id" 
    - "Favorites"."restaurantId" references "Restaurants"."id" 

# Restaurants

| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| userId          | integer       |
| email           | varchar unique|
| address         | varchar       |
| city            | varchar       |
| state           | varchar       |
| zipCode         | integer       |
| country         | varchar       |
| cuisineType     | varchar       |
| priceRange      | integer       |
| phoneNumber     | integer       |
| openHours       | varchar       |
| closingHours    | varchar       |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |

* Each restaurant is owned by one user. 
* Each restaurant can have many reservations. 
* Foreign Keys:
    - "Restaurants"."userId" references "Users"."id"

## Reservations

| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| userId          | integer       |
| restaurantId    | integer       |
| numberOfPeople  | integer       |
| ReservationTime | DateTime      |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |

* Each reservation belongs to one user. 
* Each reservation is for one restaurant. 
* Foreign Keys:
    - "Reservations"."userId" references "Users"."id"

# Reviews

| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| userId          | integer       |
| restaurantId    | integer       |
| rating          | decimal       |
| comment         | varchar       |
| reviewDate      | Datetime      |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |
* Each review belongs to one user. 
* Each review is for one restaurant. 
* Foreign Keys:
    - "Reviews"."userId" references "Users"."id"  
    - "Reviews"."restaurantId" references "Restaurants"."id"



