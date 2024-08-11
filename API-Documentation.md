## Get all products
* GET /api/products
* Successful Response:
```
{
  id: 1
  title: 'product name'
  price: 33.23
  seller: {
           userName: 'seller name'
           seller_rating:
           review_count:
          }
  quantity: 26
  preview_image: 'image url'
  created_at: "2021-11-19 20:39:36"
  updated_at: "2021-11-19 20:39:36"
}
```
* GET /api/products/:productId
```
{
  id: 1
  title: 'product name'
  seller: {
          id: 1
          username: 'seller username'
          avg_rating:
          review_count:
          }
  description: 'product description'
  price: 85.00
  images: [ // max 10 Images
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
  ]
  quantity: 3
  reviews: {
           id:
           stars:
           review:
           recommendation:
           user:
           created_at:
           updated_at:
           }
}
```