## Displaying Scooter Information:
The "ScooterItem" component is responsible for displaying detailed information about a scooter product. Here's a breakdown of the information displayed:

> Title: The scooter's title is displayed as the card header.

> Images: The component uses a Carousel from react-bootstrap to display images of the scooter. It supports multiple images for each scooter, with navigation arrows to switch between them.

> Price: The scooter's price is displayed at the bottom of the card.

> Brand: The scooter's brand or manufacturer is displayed in a card title.

> Description: A brief description of the scooter is displayed under the brand.

> Stock: The number of items available in stock is displayed along with the description.

## Edit and Delete Actions:
> Edit Button: Clicking the "Edit" button allows you to navigate to the edit page for the selected scooter. The scooter's ID is included in the URL, so you can edit the scooter's details.

> Delete Button: Clicking the "Delete" button triggers a delete action for the selected scooter. This action sends a DELETE request to the server to remove the scooter from the database. After a successful deletion, the component will call the reload() function (passed as a prop) to refresh the list of scooter items.

## Navigation:
Navigation Link: If you click on the scooter's title or "Edit" button, it will navigate you to the corresponding pages using the Link component from react-router-dom. The link will take you to the scooter's edit page or another page based on your click.

## Carousel Images:
Carousel: The component uses a Carousel to display images. The images are fetched dynamically from the scooter object passed as a prop. You can navigate through the images using the Carousel's navigation arrows.