
##Users

| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| firstName       | varchar       |
| lastName        | varchar       |
| email           | varchar unique|
| hashedPassword  | varchar       |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |

*Users can have many favorite restaurants. 
*Users can own many restaurants. 
*Users can have many reservations. 
*Users can have many reviews. 

#Favorites

| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| userId          | integer       |
| restaurantId    | integer       |
*Restaurants can be favorited by many users.
*Users can have many favorite restaurants. 

**Restaurants**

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
*Users can own many restuaraunts. 
*Users can have many reservations. 

**Reservations**

| Column          | Type          |
| --------------- | ------------- |
| id              | integer [PK]  |
| userId          | integer       |
| restaurantId    | integer       |
| numberOfPeople  | integer       |
| ReservationTime | DateTime      |
| createdAt       | timestamp     |
| updatedAt       | timestamp     |


**Reviews**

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

And here are the relationships between the tables:

- "Users"."id" < "Reservations"."userId"
- "Users"."id" < "Reviews"."userId"
- "Restaurants"."id" < "Reviews"."restaurantId"
- "Restaurants"."id" < "Reservations"."restaurantId"
- "Users"."id" < "Restaurants"."userId"
- "Users"."id" < "Favorites"."userId"
- "Restaurants"."id" < "Favorites"."restaurantId"

Please note that the relationships are not represented in the tables themselves, but as separate references.