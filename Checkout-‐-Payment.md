# Checkout - Payment

## Description

The fifth and last step of the checkout process. Here the products that are part of the order are displayed again, similar to how they were displayed in the first step(shopping cart), the difference is here the user cannot increase or decrease product quantities or remove products. Here the order products are displayed simply for the user to review them. Again the total price of all products, the price of shipping, and the total price of the order are displayed.

In order to finish the order the user has two options: 

**Pay by bank wire**: if the user clicks this option he will be redirected to a final screen where the total price of the order will be displayed along other information related to bank wire payments.

**Pay by check wire**: if the user clicks this option he will be redirected to a final screen where the total price of the order will be displayed along other information related to check wire payments.

In either case the user can finally complete his order by clicking on the 'I confirm my order button'. Doing this will reload the page and a success message reading 'Your order on My Shop is complete.' will be visible.

Once this success message appears the order is successfully completed.

The user has the option here to check his order history by clicking on a button on the bottom of the page.

## User Stories & Test Cases

* should display all the necessary elements

### As a customer, I want to see a clear summary of items in my cart with  details (product name, SKU, size, color, availability, price, discounts, quantity, and total product price(after any discounts are applied)), so that I can confirm my order:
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

### As a customer, I want to see the total price of shipping in the payment section summary, so that I can ensure there are no unexpected charges:
* should display the total price of shipping in the payment section

### As a customer, I want to see the total price of the order(total products + total shipping price) in the payment section summary, so that I can ensure there are no unexpected charges:
* should display the total price of the order in the payment section

### As a customer, I want to be able to pay by bank wire, so that I can pay in case no other methods are available:
* should allow the customer to pay by bank wire

### As a customer, I want to be able to pay by check wire, so that I can pay in case no other methods are available:
* should allow the customer to pay by check wire

[(See test cases)](https://docs.google.com/spreadsheets/d/1kpXr_fUrFI_Shkw83WUotIL5QqlGDOvn_Qg5z7SKuLU/edit?gid=1952648824#gid=1952648824) [(See test code)](https://github.com/manuel12/automation-practice/blob/master/cypress/e2e/automation-practice/checkout-payment.cy.js)
