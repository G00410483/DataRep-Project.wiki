## Viewing List of Orders:
Once you are on the "OrderList" page, you will see a table displaying a list of orders. Each row in the table represents one order and contains the following information:

> Item: The name or title of the ordered item (e.g., scooter).

> Name: The customer's name who placed the order.

> Address: The customer's address where the order should be delivered.

> Price: The total price of the order.

> Order Date: The date and time when the order was placed.

## Deleting Orders:
You have the option to delete individual orders from the list. To delete an order, follow these steps:

> Locate the order you want to delete in the table.

> In the same row as the order, there is a "Delete" button.

> Click the "Delete" button to remove the selected order.

> The order will be permanently deleted from the list.

## Refreshing the List:
After deleting an order, the table will automatically refresh to reflect the updated list of orders. The deleted order will no longer be displayed.

## Error Handling:
If there are any errors during the order deletion process, such as network issues or server errors, errors will be logged to the console. However, there may not be a user-friendly error message displayed in this code. You may consider enhancing error handling to provide more user-friendly feedback in your application.

## Order Date Formatting:
The "Order Date" column displays the date and time when each order was placed. The date is formatted using JavaScript's toLocaleString() method to make it more readable.