This module allow you to manage your transaction of MTG Products.


# Toolbar

![image](https://github.com/user-attachments/assets/5b8825d9-44d1-4fb8-b563-ca004d145ea3) search of transaction with product of typed name

![image](https://github.com/user-attachments/assets/af545991-3973-414c-9516-a8950cc186f1) create new transactions

![image](https://github.com/user-attachments/assets/7eebccbb-5046-47e1-bf08-3f711f184c31) import transaction from shoppers. See [[import orders]]

![image](https://github.com/user-attachments/assets/74a34fd3-ec0a-4717-8327-91769580efaf) reload transactions table

![image](https://github.com/user-attachments/assets/2542332f-53bc-425b-8643-687512c69d58) merge two transaction

![image](https://github.com/user-attachments/assets/b5e58b02-8b99-43da-b2c8-b87c97964ba4) validate transaction

![image](https://github.com/user-attachments/assets/ec45fe41-c34a-42aa-8763-b7a59be3c342) delete transaction

![image](https://github.com/user-attachments/assets/84e0d056-08bf-4c74-ab56-304495d6bf6a) change transaction's contact

![image](https://github.com/user-attachments/assets/61527d57-0809-46aa-8904-e07cff91ec92) generate bill

![image](https://github.com/user-attachments/assets/b7a7c034-9c4d-4d8d-9808-4382cfc45ff8) switch to editing mode

# Create an empty transaction

Firstly, switch to editing mode ![image](https://github.com/user-attachments/assets/b7a7c034-9c4d-4d8d-9808-4382cfc45ff8) to enable button ![image](https://github.com/user-attachments/assets/af545991-3973-414c-9516-a8950cc186f1).

## Add products
The products tab allow you to add item to your transaction.

![image](https://github.com/user-attachments/assets/af545991-3973-414c-9516-a8950cc186f1) add a card from your stock

![image](https://github.com/user-attachments/assets/85ac6fbd-6237-47c6-93d7-1fab48f6c1ec) add a sealed product from your stock

![image](https://github.com/user-attachments/assets/ec45fe41-c34a-42aa-8763-b7a59be3c342) remove an item

## Fill transaction's informations

use the table to update information about the transaction, like date, or reduction,...

![image](https://github.com/user-attachments/assets/f6693c42-9c2a-4cca-b693-8da6ebf3d2af)

* Reduction : type rebate value
* Items qty and total are calculated. _( qty * price of all items) - reduction + shipping cost_.
* Tracking number will allow you to get parcel information.
* Payment Method will indicate how is paid the transaction
* Direction define if you are buyer or seller
* Source and EXT Transaction ID will allow you to store the external shop / and transaction number.
* Various dates ( creation, payment, send).
* Message : juste any textual information


## Validate Transaction

If you sells cards from your stock, this button will check in your stock and reduce effective quantity. 
If there is not enought stock, error message will appear.


## Add Files

You can store any pictures, file or any files in relation with this transaction.
Just drag and drop the file in the panel

![image](https://github.com/user-attachments/assets/27cc1919-eaa8-470a-b2e1-8d798b684bea)

## Generate Bill

This button will automaticaly generate a bill in an html file and store it the "File" tab. 




# Tracking your parcel

When your transaction is marked as SENT and a tracking number is filled, you will be able to track your parcel with the selected [Tracker](Plugins#tracking)

If the Tracker detects that the package is delivered, it will mark the transaction as “delivered”

![image](https://github.com/user-attachments/assets/aa77256c-f231-4d51-a00e-2e8a3bf09ee1)




