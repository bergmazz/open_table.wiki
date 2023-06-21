
![image](https://github.com/bergmazz/open_table/assets/106289871/b4a41a2e-3544-418d-a97c-9698dced8f51)

# Users
| Column          | Type          |
| --------------- | ------------- |
| id              | integer       |
| firstName       | varchar       |
| lastName        | varchar       |
| email           | varchar unique|
| phoneNumber     | integer       |
| hashedPassword  | varchar       |
| owner           | boolean       |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |

* Users can have many favorite restaurants. 
* Users can own many restaurants. 
* Users can have many reservations. 
* Users can have many reviews. 

# Restaurants

| Column          | Type          |
| --------------- | ------------- |
| id              | integer       |
| userId          | integer       |
| restaurantName  | varchar       |
| coverImage      | url           |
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
| capacity        | int           |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |

* Each restaurant is owned by one user. 
* Each restaurant can have many reservations. 
* Foreign Keys:
    - "Restaurants"."userId" references "Users"."id"

## Reservations

| Column          | Type          |
| --------------- | ------------- |
| id              | integer       |
| userId          | integer       |
| restaurantId    | integer       |
| numberOfPeople  | integer       |
| reservationTime | DateTime      |
| status          | varchar     |
| notes           | varchar     |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |

* Each reservation belongs to one user. 
* Each reservation is for one restaurant. 
* Foreign Keys:
    - "Reservations"."userId" references "Users"."id"

# Reviews

| Column          | Type          |
| --------------- | ------------- |
| id              | integer       |
| userId          | integer       |
| restaurantId    | integer       |
| rating          | integer       |
| comment         | text          |
| reviewImage     | url           |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |
* Each review belongs to one user. 
* Each review is for one restaurant. 
* Foreign Keys:
    - "Reviews"."userId" references "Users"."id"  
    - "Reviews"."restaurantId" references "Restaurants"."id"

# Favorites

| Column          | Type          |
| --------------- | ------------- |
| id              | integer       |
| userId          | integer       |
| restaurantId    | integer       |

* Each restaurant can be favorited by many users.
* Each user can have many favorite restaurants. 
* Foreign Keys:
    - "Favorites"."userId" references "Users"."id" 
    - "Favorites"."restaurantId" references "Restaurants"."id" 

