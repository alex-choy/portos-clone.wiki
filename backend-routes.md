# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - returns the user's profile, containing user's information and their previous orders
* `POST /api/users` - create a user account

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `food_item`

* `GET /api/food_items/:food_item_id` - get information for that food item

### `orders`

* `POST /api/orders` - place a new order
* `GET /api/orders/:order_id` - get an order
* 