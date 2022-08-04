## Products

- To get all the businesses with their associated owners

  - GET /api/products


## Reviews

- To get all the reviews with their associated users & businesses
  - GET /api/reviews/:id

- To get all the reviews (no filtering)

  - GET /api/reviews

- To post a review

  - POST /api/reviews/:id/add

- To delete a review

  - DELETE / api/reviews/:id

## Shopping Carts

- To get the cart of a specific user

  - GET api/user/:id/carts/:id

- To put products into a cart

  - POST api/user/:id/carts/:id

- To remove products into a cart

  - DELETE api/user/:id/carts/:id

## Orders

- To get the orders of a specific user

  - GET /api/orders/:id

- To create/place an order

  - POST /api/orders

