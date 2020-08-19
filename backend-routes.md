# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns the user's profile, containing user's information and their previous orders
* `POST /api/users` - create a user account

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `food_items`

* `GET /api/food_items/:id` - show food item
* `GET /api/food_items/` - show all food item
* `GET /api/orders/:order_id/food_items` - index the order's food items

### `orders`

* `POST /api/orders` - new order
* `PATCH /api/orders/:order_id` - update order
* `DELETE /api/orders/:order_id` - delete order

Note: `orders` does not require a `GET /api/orders/:order_id` route. We will store a `user`'s orderIds in the state.
