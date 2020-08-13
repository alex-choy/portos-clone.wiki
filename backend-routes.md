# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:user_id` - returns the user's profile, containing user's information and their previous orders
* `POST /api/users` - create a user account

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `food_item`

* `GET /api/food_items/:food_item_id` - get information for that food item
* `GET /api/orders/:order_id/food_items` - get information for the order's food items

### `orders`

* `GET /api/users/:user_id/orders` - get a user's orders
* `POST /api//orders` - place a new order

Note: `orders` does not require a `GET /api/orders/:order_id` route. We will store a `user`'s orderIds in the state.

### `ordered_food_items`

* `GET /api/:user_id/orders/:order_id/ordered_food_items` - get items of a specific order
* `POST /api/ordered_food_items` - create new ordered items

### `displayed_food_items`

* `GET /api/displayed_food_items` - get all food items on display
* `GET /api/displayed_food_items/:displayed_food_item_id` - get a specific displayed food item's information (is this needed?)
