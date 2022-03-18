#### Story 1:
- As a vendor, I want to be able to add a product to sell to the website by entering its name, price, choosing the category it belongs to and setting the price
 - Part of Item View 
---
#### Story 2:
- As a user, I want to be able to search products by category, click on one product, select the quantity of the item I want to add to my cart, see what’s in the cart, and remove items I don’t want from my cart. 
    - Part of Home View (Search bar)
    - Part of Item View (add to my cart)
    - Part of MyCart View (see and remove item from the cart)
The acceptance test for cart view would consist of following:

1. Dynamically read item with same user ID when user add them into the cart

Result: By checking the UID of the item with user, listed item will be displayed automatically to the according user’s cart
Capable to adding amount to individual item

2. Result: the quantity of the item displayed in cart will be updated in database as well as on the cart
Capable of remove item

Result: by removing item, the item component will be removed from database

3. Capable of connecting to the checkout page

Result: the URL page to the next checkout page is valid

4. Displaying various size of item image with identical format

Result: All images will be forced to fix inside a 220 by 220 pixels image box

---
#### Story 3:
- As a user, I want to be able to checkout from the cart page and be able to pay using the information that was previously saved to my account. If I never entered my info before, I want my information to be saved for the next purchase.
    - MyCart View (hit checkout)
    - Payment page (pay, save info)
    - Payment confirmation page

The acceptance test for user story #3:

-	The user will checkout using saved information or entering new payment information
-	The website will save customer's payment information in case of a first time purchase

Result: The user gets informed once the checkout process has successfully been done

---
#### Story 4: 
- As a user, I want to be able to see all my previous orders, and be able to cancel an order I no longer want to receive.
    - MyProfile View -> MyOrders View

The acceptance test for user story #4 consists of the following:

1. The user logs in to their account by typing in their user email and password 

Result: the website will search for the data base containing the information on orders associated with that user account

2. The website will display the order history page 

Result: user will be able to see their order history in the order history page

3. If the user wishes to cancel an order, they can click the cancel button next to that specific order

Result: the website will be able to delete that particular order from the data base 

---
Acceptance testing:

Test #1: Creation of an item

a) Create an item that includes filters, categories, a description, specifications, a condition and titles

b) The website should re-direct you to the aforementioned item

Result: SUCCESS

Test #2: Uploading of an image

a) Upload an image through the create item page

b) Whenever the item is loaded, the image should also be loaded

Result: SUCCESS

Test #3: Filter combination specific item stocks and prices

a) Create a category with multiple filters

b) Specify the stock and price of each of the filters

c) Go to the item's page of the item and select a filter

d) The item should have the same stock and price as it was defined in creation

Result: SUCCESS

All tests are successful, story is completed.

---
#### Bonus Story (Sprint 3)
- As a user, I want to be able to view all my basic information, as well as all the item that I am selling in the case that I am a vendor. Furthermore, I want to be able to edit said basic information and have them saved and presented. 

The acceptance test for user story #3 consist of the following: 
- Test #1. 
    - Test criteria: Upon page open, the profile picture, username, user type, phone number, email, address, and user description shall all be displayed to the user. 
    - Test: User will open and inspect the page. 
    - Result: all aforementioned information was displayed. System is accepted. 
- Test #2. 
    - Test criteria: Upon clicking the “Edit” button, the user shall be able to change all displayed information. Upon clicking the “save” button while on this view, all the changes the user made shall be saved. 
    - Test: User will click on the “edit” button, try to edit the content of the text field, then click the “save” button. 
    - Result: upon clicking the “edit” button, all text fields turn into text boxes that the user can enter information into, allowing user to edit their basic information. After the user clicks the “save” button, all the information that they have entered are now information being presented on the website. System is accepted. 
