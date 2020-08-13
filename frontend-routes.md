# Frontend Routes

Component hierarchy will look like this:
* `Root`
  * `App`
    * `NavBar`
    * (main component here)
    * `Footer`

We will have these routes render the components:
* `/`
  * `Homepage` ?
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:user_id`
  * `UserInfo`
  * `OrderList`
    * `OrderListItem`
      * `OrderItem`
* `/food`
  * `FoodTypesList`
    * `FoodTypeListItem`
* `/dish-type/:dish_type`
  * `FoodItemList`
    * `FoodItem`
* `/cart`
  * `ShoppingCartContainer`
    * `ShoppingCart`
      * `ShoppingCartList`
        * `ShoppingCartListItem`
* `/order`
  * `FoodItemList`
    * `FoodItem`
  * `OrderSummaryList`
    * `OrderSummaryListItem`
* `/checkout`
  * `CheckOutList`
    * `CheckoutListItem` 