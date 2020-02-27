
***

{
  entities:{
      users: {
          101: {
                  id: 101,
                  username: "Jaya",
                  email: "jaya@test.com",
                  address: "99 Street Name, City, CA 99999",
                },
          102: {
                  id: 102,
                  username: "Shopper1",
                  email: "shopper1@test.com",
                  address: "99 Street Name, City, NY 99999",
               }
            },
      vendors: {
          501: {
                  id: 501,
                  vendor_name: "Crafty Jewellery",
                  owner_id: 101
               }
             },
       products: {
          1001: {
                  id: 1001
                  product_name: "CJRedStoneEarrings",
                  price: 24.99,
                  short_desc: "Garnet Birthstone Earrings",
                  vendor_id: 501,
                  category: "Jewellery"
             },
          1002: {
                  id: 1002
                  product_name: "CJGoldEarrings",
                  price: 34.99,
                  short_desc: "Gold Earrings",
                  vendor_id: 501,
                  category: "Jewellery"
                }
              },
        reviews: {
            1: {
                  id: 1,
                  user_id: 102,
                  product_id: 1001,
                  rating: 5,
                  body: "Elegant and soft texture"
               },
            2: {
                  id: 2,
                  user_id: 102,
                  product_id: 1002,
                  rating: 4,
                  body: "Lovely color of the Garnet" 
               }
            },
        shopping_carts: {
            505: {
                  user_id: 102,
                }
            },
        cart_items: {
            2011: {
                  id: 2011,
                  product_id: 1001,
                  user_id: 102,
                  quantity: 1,
                  cart_id: 505
              },
            2012: {
                  id: 2012,
                  product_id: 1002,
                  user_id: 102,
                  quantity: 1,
                  cart_id: 505           
              }
         },
      },
    session: {
        current_user: 102
      },
    errors: {
        session: ["Incorrect email/password combination"],
        user: [],
        cart: ["Your cart is empty"],
        review: []
      }
}