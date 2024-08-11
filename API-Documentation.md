## Products

### Get all Products

Returns all the products.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products
  * Body: none

* Successful Response
  * Status Code: 200
  * Body:

    ```json
    {
        "id": 1,
        "title": "product name",
        "price": 33.23,
        "seller": {
                 "id": 1,
                 "userName": "seller name",
                 "profile_url": "url for profile pic",
                 "seller_rating": 4.6,
                 "review_count": 34
        },
        "quantity": 26,
        "category_id": 1,
        "description": "product description",
        "preview_image": "image url",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

### Get details of a product from an id

Returns the details of a prodcut specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Body:

    ```json
     {
        "id": 1,
        "title": "product name",
        "price": 33.23,
        "seller": {
                 "id": 1,
                 "userName": "seller name",
                 "profile_url": "url for profile pic",
                 "seller_rating": 4.6,
                 "review_count": 34
        },
        "quantity": 26,
        "category_id": 1,
        "description": "product description",
        "preview_image": "image url",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "product_images": [
          {
            "id": 1,
            "url": "image url",
            "preview": true
          },
          {
            "id": 2,
            "url": "image url",
            "preview": false
          }
        ],
    }
    ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Body:

    ```json
    {
      "error": "No row was found when one was required",
      "message": "Product could not be found."
    }
    ```

## Reviews

### Get all Reviews by a Products's id

Returns all the reviews that belong to a product specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:productId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Body:

    ```json
      [
        {
          "id": 1,
          "product_id": 1,
          "review": "This was an awesome product!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "user": {
            "id": 1,
            "username": "johnDoe",
            "profile_url": "image url"
          },
        }
      ]
    ```

* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Body:

    ```json
    {
      "error": "No row was found when one was required",
      "message": "Product could not be found."
    }
    ```
