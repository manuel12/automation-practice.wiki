### `fillCreateAccountEmail`

_Fills the email field in the create account form._

Parameters:  
* _userCredentials_ -User credentials object containing personal information including email.
* _userCredentials.email_ - The user's email address.


### `fillYourPersonalInfo`

_Fills the personal information fields in the create account form._

Parameters:  
* _userCredentials_ -User credentials object containing personal information.
* _userCredentials.firstName_ - The user's first name.
* _userCredentials.lastName_ - The user's last name.
* _userCredentials.password_ - The user's password.
* _userCredentials.days_ - The day of birth.
* _userCredentials.months_ - The month of birth.
* _userCredentials.years_ - The year of birth.


### `signUpUser`

_Signs up a user by filling in the create account form and personal information._

Parameters:  
* _userCredentials_ -User credentials object containing email, personal information, etc.



### `loginUser`

_Logs in a user by filling in the login form._

Parameters:  
* _userCredentials_ -User credentials object containing email and password.
* _userCredentials.email_ -The user's email address.
* _userCredentials.password_ -The user's password.
* _[testInvalidLogin=false]_ -Flag to indicate whether to test for an invalid login.



### `searchProduct`

_Searches for a product using the search box._

Parameters:  
* _productQuery_ -The query string for the product search.

### `clickNavSection`

_Clicks on a navigation section._

Parameters:  
* _navSection_ -The navigation section to click (e.g., "women", "dresses", "t-shirts", "blog").

### `addProductToCart`

_Adds a product to the cart._

Parameters:  
* _productData_ -Data about the product to add to the cart.
* _productData.productNum_ - The product number to add (1 = first product, 2 = second product, and so on).
* _productData.color=null_ - The color of the product. Defaults to null if not provided.
* _productData.size=null_ - The size of the product. Defaults to null if not provided.
* _productData.quantity=null_ - The quantity of the product. Defaults to null if not provided.


### `removeProductFromCart`

_Removes a product from the cart._

Parameters:  
* _productNum_ -The product number to remove (e.g., "1", "2", etc.).


### `checkElemText`

_Retrieves an element and asserts its text content._

Parameters:  
* _element_ -Selector of the element to retrieve.
* _...texts_ -Expected text content of the element.