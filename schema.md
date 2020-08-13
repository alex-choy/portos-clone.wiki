## `users`
| **Name**          | **Data Type** |**Details**                |
| ------------------|:-------------:| :-------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `shopping_cart_id`| string        | not null, unique          |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |


## `food_items`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, indexed, unique |
| `order_id`        | integer       | not null, indexed, foreign key |
| `price`           | integer       | not null |
| `image_url`       | string        | not null |
| `description`     | string        | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `order_id` refers to `orders`

## `orders`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `purchaser_id`    | integer       | not null, indexed, foreign key |
| `food_item_id`    | integer       | not null, indexed, foreign key |
| `quantity`        | integer       | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `purchaser_id` refers to `users`
* `food_item_id` refers to `food_items`

## `displayed_food_items`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `food_item_id`    | integer       | not null, indexed, foreign key |
| `quantity`        | integer       | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `food_item_id` refers to `food_items`

# MIGHT NOT NEED THESE
## `ordered_food_items`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `order_id`        | integer       | not null, indexed, foreign key |
| `food_item_id`    | integer       | not null, indexed, foreign key |
| `quantity_ordered`| integer       | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `order_id` refers to `orders`
* `food_item_id` refers to `food_items`
* index on `[:order_id, :food_item_id], unique: true`

## `shopping_cart`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `user_id`         | integer       | not null, indexed, foreign key |
| `shopping_cart_id`| integer       | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `user_id` references to `users`
* index on `user_id`

## `transactions`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `food_item_id`    | integer       | not null, indexed, foreign key |
| `purchaser_id`    | integer       | not null, indexed, foreign key |
| `shopping_cart_id`| integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |

* `purchaser_id` references `users`
* `food_item_id` references `food_item`
* `shopping_car_id` referencers `shopping_cart`
* index on `purchaser_id` 
* index on `food_item_id` 
* index on `shopping_cart_id`


