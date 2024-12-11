# Checkout - Shopping Cart Summary

* should display all the necessary elements

### As a customer, I want to see a clear summary of items in my cart with  details (product name, SKU, size, color, availability, price, discounts, quantity, and total product price(after any discounts are applied)), so that I can confirm my order:

* should display any items added to cart in cart summary
* should display items inside their respective cart elements
* should display product name of any item added to cart
* should display SKU of any item added to cart
* should display size of any item added to cart
* should display color of any item added to cart
* should display availability of any item added to cart
* should display price of any item added to cart
* should display discounts of any item added to cart
* should display quantity of any item added to cart
* should display total product price of any item added to cart

### As a customer, I want to be able to update the quantity of items in the shopping cart summary, so that I can correct any issues with quantity:
* should allow the customer to update(increasing) the quantity of items in the shopping cart
* should allow the customer to update(decreasing) the quantity of items in the shopping cart

### As a customer, I want to be able to remove any items in the shopping cart summary, so that I can remove unwanted items:
* should allow customer to remove any items from the shopping cart

### As a customer, I want to see the total price of items in the shopping cart summary, so that I can ensure there are no unexpected charges:
* should display the total price of items in the shopping cart

### As a customer, I want to see the total price of shipping in the shopping cart summary, so that I can ensure there are no unexpected charges:
* should display the total price of shipping in the shopping cart

### As a customer, I want to see the total price of the order(total products + total shipping price) in the shopping cart summary, so that I can ensure there are no unexpected charges:
* should display the total price of the order in the shopping cart

### As a customer, I want to see my delivery address in the shopping cart summary, so that I can confirm correct address:
* should display my delivery address in the shopping cart

### As a customer, I want to see my invoice address in the shopping cart summary, so that I can confirm correct address:
* should display my invoice address in the shopping cart

### As a customer, I want to be able to proceed to the next checkout section:
* should allow customer to continue to next section

[(See test cases)](https://docs.google.com/spreadsheets/d/1kpXr_fUrFI_Shkw83WUotIL5QqlGDOvn_Qg5z7SKuLU/edit?gid=0#gid=0) [(See test code)](https://github.com/manuel12/automation-practice/blob/master/cypress/e2e/automation-practice/checkout-shopping-cart.cy.js)

# Checkout - Shopping Cart Summary - EP test cases
### Product Quantity:
- should a product quantity of a minus number as an invalid quantity partition
- should a product quantity of a 0 number as an invalid quantity partition
- should a product quantity higher than the product's available stock as an invalid quantity partition
- should a product quantity of higher than 0 and lower than the product's available stock as a valid quantity partition

# Checkout - Shopping Cart Summary - BVA test cases
### Product Quantity:
- should have boundary for invalid quantity partition  at 0
- should have lower boundary for valid quantity partition at 1
- should have upper boundary for valid quantity partition at 'amount available in stock'
- should have boundary for invalid quantity partition at 'amount available in stock' + 1


# Checkout - Sign In

* should display all the necessary elements

## As a logged out customer, I want the 'Create An Account' form to appear on checkout, so that I can create a new account:
* should display 'Create An Account' form on checkout 'Sign In' section

## As a logged out customer, I want the 'Already Registered?' form to appear on checkout, so that I can log in to my account:
* should display 'Already Registered?' form on checkout 'Sign In' section

## As a customer, I want to be able to proceed to the next checkout section:
* should allow customer to continue to next section

[(See test cases)](https://docs.google.com/spreadsheets/d/1kpXr_fUrFI_Shkw83WUotIL5QqlGDOvn_Qg5z7SKuLU/edit?gid=915695272#gid=915695272)

# Checkout - Address

* should display all the necessary elements

## As a customer, I want to be able to choose my preferred delivery address in checkout 'Address' section:
* should allow customer to choose delivery address

## As a customer, I want to be able to choose my delivery address as billing address for tax purposes:
* should allow customer to choose delivery address as billing address

## As a customer, I want to be able see my delivery address displayed in checkout 'Address' section:
* should display delivery address details

## As a customer, I want to be able to update my delivery address displayed in checkout 'Address' section:
* should allow customer to update delivery address details

## As a customer, I want to be able see my billing address displayed in checkout 'Address' section:
* should display billing address details

## As a customer, I want to be able to update my billing address displayed in checkout 'Address' section:
* should allow customer to update billing address details

## As a customer, I want to be add a new address in checkout 'Address' section:
* should allow customer to add a new address

## As a customer, I want to add a comment about my order, so that I can give additional information:
* should allow customer to add a comment about the order

## As a customer, I want to be able to proceed to the next checkout section:
* should allow customer to continue to next section

[(See test cases)](https://docs.google.com/spreadsheets/d/1kpXr_fUrFI_Shkw83WUotIL5QqlGDOvn_Qg5z7SKuLU/edit?gid=920336277#gid=920336277) [(See test code)](https://github.com/manuel12/automation-practice/blob/master/cypress/e2e/automation-practice/checkout-address.cy.js)

# Checkout - Shipping

* should display all the necessary elements

## As a customer, I want to choose a shipping option for my order, so that I can select one that best fits my need:
* should allow customer to choose a shipping option

## As a customer, I want to see the cost of my selected shipping method, so that I can know there are no unexpected charges:
* should display cost of shipping

## As a customer, I want to be able to agree to a 'Terms of Service' checkbox, so that I can know exactly the terms of my order:
* should allow customer to agree to 'Terms of Service' 

## As a webmaster, I want customers to have to agree to the 'Terms of Service' in order to proceed, so that I can be sure they understand them:
* should display 'You must agree to the 'Terms of Service' before continuing' message when trying to continue without agreeing to them.

## As a customer, I want to be able to proceed to the next checkout section:
* should allow customer to continue to next section

[(See test cases)](https://docs.google.com/spreadsheets/d/1kpXr_fUrFI_Shkw83WUotIL5QqlGDOvn_Qg5z7SKuLU/edit?gid=2056914532#gid=2056914532) [(See test code)](https://github.com/manuel12/automation-practice/blob/master/cypress/e2e/automation-practice/checkout-shipping.cy.js)

# Checkout - Payment

* should display all the necessary elements

## As a customer, I want to see a clear summary of items in my cart with  details (product name, SKU, size, color, availability, price, discounts, quantity, and total product price(after any discounts are applied)), so that I can confirm my order:
* should display any items added to cart in cart summary
* should display product name of any item added to cart
* should display SKU of any item added to cart
* should display size of any item added to cart
* should display color of any item added to cart
* should display availability of any item added to cart
* should display price of any item added to cart
* should display discounts of any item added to cart
* should display quantity of any item added to cart
* should display total product price of any item added to cart

## As a customer, I want to see the total price of shipping in the payment section summary, so that I can ensure there are no unexpected charges:
* should display the total price of shipping in the payment section

## As a customer, I want to see the total price of the order(total products + total shipping price) in the payment section summary, so that I can ensure there are no unexpected charges:
* should display the total price of the order in the payment section

## As a customer, I want to be able to pay by bank wire, so that I can pay in case no other methods are available:
* should allow the customer to pay by bank wire

## As a customer, I want to be able to pay by check wire, so that I can pay in case no other methods are available:
* should allow the customer to pay by check wire

[(See test cases)](https://docs.google.com/spreadsheets/d/1kpXr_fUrFI_Shkw83WUotIL5QqlGDOvn_Qg5z7SKuLU/edit?gid=1952648824#gid=1952648824) [(See test code)](https://github.com/manuel12/automation-practice/blob/master/cypress/e2e/automation-practice/checkout-payment.cy.js)
