Welcome to the Ecletsy wiki!

# Database Schema

## users
<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>constraints</th>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>username</td>
    <td>string</td>
    <td>not null,indexed, unique</td>
  </tr>
  <tr>
    <td>password_digest</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>session_token</td>
    <td>string</td>
    <td>not null,indexed, unique</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>address</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>birthday</td>
    <td>date</td>
    <td></td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* index on username, unique: true
* index on session_token, unique: true
* index on email, unique: true

## vendors

<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>constraints</th>
  </tr>
  <tr>
    <td>vendor_id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>vendor_name</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>owner_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* owner_id references users
* index on owner_name, unique: true
* index on owner_id

## products

<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>constraints</th>
  </tr>
  <tr>
    <td>product_id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>product_name</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>price</td>
    <td>float</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>short_desc</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>long_desc</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>vendor_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign_key</td>
  </tr>
  <tr>
    <td>category</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>type</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>color_tag</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* vendor_id references vendors
* index on vendor_id
* index on product_name, unique: true

## reviews

<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>constraints</th>
  </tr>
  <tr>
    <td>review_id</td>
    <td>integer</td>
    <td>not null, primary_key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>product_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>rating</td>
    <td>integer</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>body</td>
    <td>text</td>
    <td></td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* user_id references users
* product_id references products
* index on user_id
* index on product_id
* rating has to be between 1 and 5

## shopping_carts

<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>constraints</th>
  </tr>
  <tr>
    <td>cart_id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign_key</td>
  </tr>
  <tr>
    <td>transaction_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* user_id references users
* transaction_id references transactions
* index on user_id
* index on transaction_id

## cart_items

<table>
  <tr>
    <th>column name</th>
    <th>data type</th>
    <th>constraints</th>
  </tr>
  <tr>
    <td>item_id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>product_id</td>
    <td>integer</td>
    <td>not null, foreign key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>quantity</td>
    <td>integer</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* product_id references products
* user_id references users
* index on user_id

## transactions

<table>
  <tr>
    <th>column name</th>
    <th>date type</th>
    <th>constraints</th>
  </tr>
  <tr>
    <td>transaction_id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>cart_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>amount</td>
    <td>float</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* cart_id references shopping_carts
* user_id references users
* index on cart_id, unique: true
* index on user_id
