# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Products

* A user can create, edit, delete a product.
  
  * `GET /api/products/`
  * `POST /api/products/`
  * `PUT /api/products/:id/`
  * `DELETE /api/products/:id/`


## Reviews

* A user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.

  * `GET /api/reviews/:id`
  * `DELETE /api/reviews/:id`
  * `POST /api/reviews`
  * `PUT /api/reviews/:id`


## Cart

* A logged in user can edit or delete to their cart.
   
  * `GET /api/cart
  * `POST /api/cart/`
  * `PUT /api/cart/:id/`
  * `DELETE /api/cart/:id/`

## Order List

* A logged in user will have an order list with their previous orders.
  
  * `POST /api/library/:userid`
  * `GET /api/library/:userid`



