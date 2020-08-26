## `users`
| **Name**          | **Data Type** |**Details**                |
| ------------------|:-------------:| :-------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `shopping_cart_id`| integer       | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `shopping_car_id, unique: true`

## `food_items`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `category_id`     | integer       | not null, indexed, foreign_key |  
| `name`            | string        | not null, indexed, unique |
| `quantity`        | integer       | not null |
| `price`           | integer       | not null |
| `description`     | string        | not null |
| `image_url`       | string        | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `category_id` refers to `categories`
* index on `category_id`


## `categories`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, unique |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |


## `orders`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `buyer_id`        | integer       | not null, indexed, foreign key |
| `notes`           | text          |  |
| `pickup_time`     | string        | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `buyer_id` refers to `users`
* index on `buyer_id`

## `ordered_food_items`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `order_id`        | integer       | not null, indexed, foreign key |
| `food_item_id`    | integer       | not null, indexed, foreign key |
| `quantity`        | integer       | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `order_id` refers to `orders`
* `food_item_id` refers to `food_items`
* index on `[:order_id, :food_item_id], unique: true`



