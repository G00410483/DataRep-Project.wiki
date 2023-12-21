## Adding Scooter Details:
Once you are on the "Create" page, you can start adding details for the new scooter product. Here's how to input the required information:

> Name: Enter the name or title of the scooter product in the "ADD NAME" field.

> Cover: Provide a URL or image path for the scooter's cover image in the "ADD COVER" field.

> Brand: Enter the brand or manufacturer of the scooter in the "ADD BRAND" field.

> Price: Specify the price of the scooter in the "ADD PRICE" field.

> Description: Write a description of the scooter in the "ADD DESCRIPTION" field. This field allows for a longer text input.

> Quantity: Set the quantity of the scooter available in stock. Use the "ADD QUANTITY" field to enter a number between 1 and 10.

## Saving the Scooter Information:
After filling out all the required fields, click the "Save" button located at the bottom of the form. This will trigger the form submission process.

## Submitting the Form:
Upon clicking the "Save" button, the information you entered will be sent to the specified backend server endpoint using a POST request. The POST request includes the scooter's details in the request body.

## Successful Submission:
If the POST request is successful and the scooter information is saved successfully on the server, you will receive an alert message saying "Scooter added successfully!".

## Navigating Back:
After successfully adding the scooter, you will be automatically redirected to the main content page ("/") by using the useNavigate hook.