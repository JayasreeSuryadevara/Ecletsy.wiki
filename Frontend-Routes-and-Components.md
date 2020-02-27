**Frontend components are organized as follows:**

* Root
* App
* NavBar
* (main component goes here)
* Footer

**Main Component:**
The following routes, defined in App, will render components between NavBar and Footer.

* / -- When not logged in
*** ProductIndex
* / -- When logged in
*** ProductIndex
*** Favorites(Bonus)
*** Shopping Cart Items

* SessionForm
***/signup

* LoginForm
***/users/:userId

**ProductsBar**
The following routes, defined in App, will render components between Header and Footer.
* /
**** ProductsIndex
*/products
**** ProductsIndex
* /product/:id
**** ProductShow
* /checkout/cart 
****CartItemsIndex
*/product/:id/review
****ReviewForm

***
