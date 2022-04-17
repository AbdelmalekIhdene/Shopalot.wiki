#### Story 1:
- As a vendor, I want to be able to add a product to sell to the website by entering its name, price, choosing the category it belongs to and setting the price
 - Part of Item View 

- Test #1.
    - Test criteria: The user can modify item name, item condition, refund policy, order processing delays, description, name, value, and category of the item they would like to add. 
    - Test: The user will try to type into the text box and modify the content. 
    - Result: All aforementioned contents are modifiable. 

- Test #2.
    - Test criteria: the user can upload a new item picture by clicking the “choose image” button. 
    - Test: The user will click the “choose image” button and attempt to upload a new image.
    - Result: Upon clicking the “choose image”, a window pops up that allows them to select an image from their file system. When the user selects an image, the image will be uploaded to the website and will be used for the new item. 

- Test #3. 
    - Test criteria: The user can enter the name and value of the item, then add them to the item by clicking “Add Specification”. 
    - Test: The user will enter name and value, and click “add specification”
    - Result: Upon clicking “Add Specification”, the specification will be added to the item. This process can be repeated multiple times to add as many specifications as the user wishes. 

- Test #4. 
    - Test criteria: The user can click on “Add new category” to add a new category that does not exist in the selection. 
    - Test: The user will attempt to add a category by clicking on the “Add new category” button. 
    - Result: Upon clicking “Add category”, the user is presented with a window that allows them to type the category name and allows them to enable up to 2 filters. If a filter is enabled, the user is allowed to enter Filter name and option name. Enabling the second option allows the user to enter name and option for both filters. 

- Test #5. 
    - Test criteria: After any of the field is edited, a “create item” button will appear that allows the user to add the items.
    - Test: The user will give the item a name and attempt to create the item using the “create item”
    - Result: The item is created successfully and can be viewed form the home page. 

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

- Test #1
    - Test criteria: Upon the page opening, loads and displays the user shipping and billing information if it is currently stored in the database, based on the user ID associated with the logged account. If the user currently logged in doesn’t have any information stored in the database, a blank form loads instead.
    - Test: The page opens and see the page. 
    - Result: The information is displayed to the user.
- Test #2
    - Test criteria: User can click on a box and add or modify their information, depending on whether the information was preloaded into the form or not.
    - Test: The user clicks on a box and modifies their information.
    - Result: The information is modified in the form, stored locally to allow the user to navigate through the form without losing their changes until they press “submit”.
- Test #3
    - Test criteria: User has two options to navigate through the form: previous and next. If they click on previous, it brings them to the previous step of the form. If they click on next, it brings them to the next step of the form.
    - Test: The user clicks on a button.
    - Result: User can navigate through the form at their will. Any input they entered in the text boxes is stored in the form.
- Test #4
    - Test criteria: User can submit their order by clicking on the “submit” form.
    - Test: The user clicks on the submit button, which sends the information to the database.
    - Results: The information is successfully sent to the database and the user is shown an order confirmation screen.
- Test #5
    - Test criteria: User can choose to navigate to their orders page, or return to the home page.
    - Test:  The user will click on the of the two buttons.
    - Results: The page they navigated to is successfully loaded.


---
#### Story 4: 
- As a user, I want to be able to see all my previous orders, and be able to cancel an order I no longer want to receive.
    - MyProfile View -> MyOrders View

The acceptance test for user story #4 consists of the following:

1. The user logs in to their account by typing in their user email and password 

Result: the website will search for the data base containing the information on orders associated with that user account

2. The website will display the order history page 

Result: user will be able to see their order history in the order history page


---
#### Story 5: 
- As a user, I want to be able to cancel an order I no longer want to receive.

1. A cancel button appears next to the order one wishes to cancel.

Result : the website will be able to use a delete function once the cancel button is clicked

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
- As a user, I want to be able to view all my basic information, including my username, my email, my profile picture, whether I’m a vendor or a customer, my phone number, my address, and my user description. Furthermore, I want to be able to edit all aforementioned information besides my username and my email. 
The acceptance test for user story #3 consist of the following:

- Test #1.
    - Test criteria: Upon page open, the profile picture, username, user type (vendor or customer), phone number, email, address, and user description shall all be displayed to the user.
    - Test: User will open and inspect the page.
    - Result: All listed information is displayed. System is accepted. 
- Test #2.
    - Test criteria: Upon clicking the “Edit” button, the application will enter the edit mode. In edit mode, the user shall be able to change the user type by clicking an option, and to enter information into phone, address, and user description. 
    - Test: User will click on the “edit” button, and try to edit the content 
    - Result: upon clicking the “edit” button, all text fields turn into text boxes that the user can enter information into, allowing user to edit their basic information. 
- Test #3.
    - Test criteria: In edit mode, the user will have 2 additional buttons in place of the edit button: save and cancel. Upon clicking the “save” button, all information the user entered will be saved to the firebase, and the application will exit edit mode. Upon clicking the “cancel” button, the application will exit edit mode without saving any information. 
    - Test: The user will enter the edit mode, modify some information, and click the “save” button. Then the user will enter the edit mode again, modify some information, and click the “cancel” button. 
    - Result: Upon clicking the “save” button, user changes is saved. The saved information will persist even if the website is closed then re-opened. Upon clicking the “cancel” button, user changes is discarded and the displayed information is reverted to what it had before. 
- Test #4. 
    - Test criteria: In edit mode, the user can upload a new profile picture by clicking the “choose image” button beneath the profile picture. The new profile picture can be saved by clicking the “save” button and discarded by clicking the “cancel” button. 
    - Test: The user will click the “choose image” button and attempt to upload a new image. 
    - Result: Upon clicking the “choose image”, a window pops up that allows them to select an image from their file system. When the user selects an image, the image will be uploaded to the website. By clicking the “save” button, the profile picture is saved and will persist across browser re-open. By clicking the “cancel” button, the profile picture is reverted to the old one. 
---
Acceptance testing:

Add reviews to items story

Test #1: Creation of a review

a) Open an item

b) Open the review dialog

c) Fill the dialog

d) Press on the confirmation button

e) A new review should pop up

Result: SUCCESS

Test #2: Editing of review

a) Press on the blue pen at the top-left of the card

b) Change the values in the dialog

c) Press on the confirmation button

d) The card should be updated

Result SUCCESS

Test #3: Deleting a review

a) Press on the red trash can at the top-left of the card

b) The review should get deleted

Test #4: 

a) Change the select to "Highest Rating"

b) The reviews should be updated to have highest rating at the top

c) Change the select to "Lowest Rating"

d) The reviews should be updated to have lowest rating at the top

e) Change the select to "Newest"

f) The reviews should be updated to have newest at the top

g) Change the select to "Oldest"

h) The reviews should be updated to have lowest rating at the top

