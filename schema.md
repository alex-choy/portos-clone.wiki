## `users`
| **Name**          | **Data Type** |**Details**                |
| ------------------|:-------------:| :-------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |


## `food_item`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, indexed, unique |
| `price`           | integer       | not null |
| `image_url`       | string        | not null |
| `description`     | string        | not null |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |

* association to a shopping cart? is it a session?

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

## `order_ids`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| :-----|
| `id`              | integer       | not null, primary key |
| `purchaser_id`    | integer       | not null, indexed |
| `transaction_id`  | integer       | not null, indexed |
| `created_at`      | datetime      | not null |
| `updated_at`      | datetime      | not null |
* `purchaser_id` refers to `users`
* `transaction_id` refers to `transactions`
* index on [:purchaser_id, :transaction_id], unique: true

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


