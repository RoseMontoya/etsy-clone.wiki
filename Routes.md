# Frontend Routes
home: / 

Current user products: /products/current

Current user favs: /favorites/current

Product page: /products/:product_id 

Create Product: /products/new 

update product: shop/products/:product_id/edit 

cart: /cart

purchased: /cart/success

reviews: /reviews/current

***

# Backend Routes

*** All routes will be prefixed with /api ***

## User 

Get current User: /session GET

Login: /session POST

Sign up: /user POST

## Product

Get All Products: /products GET

Get All Products of Current User: /products/current GET

??? Get All Products by User Id: /products/:userId GET ???

Get Product by Product Id: /products/:productId GET

Create New Product: /products POST

Add Image to Product based on Product Id: /products/:productId/images POST

Edit Product: /products/:productId PUT

Delete Product: /products/:productId DELETE

## Review

Get all Reviews of Current User: /reviews/current GET

Get all Reviews by User Id: /products/:userId/reviews GET ????

Get all Reviews by Product Id: /products/:productId/reviews GET

Create a Review: /products/:productId/reviews POST

Edit a Review: /reviews/:reviewId PUT

Delete a Review: /reviews/:reviewId DELETE

## Cart

Get Cart of Current User: /carts/current GET

Create Cart: /carts POST

Add Item to Cart: /carts/:cartId/items POST 

Update Item in Cart: /cart-items/:itemId PUT

Delete Cart: /carts/:cartId DELETE

Delete Cart Item: /cart-items/:itemId DELETE

## Favorites

Get Favs of Current User: /favorites/current GET

Add Fav: /favorites POST

Delete Favs: /favorites/:favoriteId DELETE

## Images

Edit Product Image: /product-image/:imageId PUT

Delete Product Image: /product-image/:imageId DELETE
