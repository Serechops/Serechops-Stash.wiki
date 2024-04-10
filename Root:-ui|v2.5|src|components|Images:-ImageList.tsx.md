## `ImageList.tsx`

The `ImageList.tsx` file contains several React components related to displaying lists of images, including a wall display and a grid display. It also provides functionality for exporting images and viewing images in a lightbox.

1. **ImageWall Component**:
   - Renders a gallery wall display of images using the `react-photo-gallery` library.
   - Each image is represented as a thumbnail with clickable functionality to open the image in a lightbox.
   - The number of columns in the gallery is dynamically calculated based on the container width.

2. **ImageListImages Component**:
   - Renders either a grid or wall display of images based on the `DisplayMode` specified in the filter.
   - Uses `ImageGridCard` for grid display and `ImageWall` for wall display.
   - Handles the logic for pagination, selection, and slideshow of images.

3. **ImageItemList Component**:
   - Utilizes the `makeItemList` function to create a generic list component for images.
   - Provides functionality for filtering, pagination, selection, and operations on images.
   - Renders the appropriate content based on the filter mode and display mode.
   - Includes options for exporting images, viewing random images, and handling keybinds.

### Example Modification:

Let's say you want to add a button to toggle between grid and wall display modes. Here's how you can modify the `ImageList` component:

```typescript
import { Button } from "react-bootstrap";

// Inside the ImageList component, before the return statement, add the following button:
<Button onClick={toggleDisplayMode}>
  Toggle Display Mode
</Button>

// Add the toggleDisplayMode function:
function toggleDisplayMode() {
  // Implement logic to toggle between grid and wall display modes
}
```

### Explanation:

1. Toggle Display Mode Button:
* Adds a button with the text "Toggle Display Mode" before the main content of the ImageList component.
* The button triggers the toggleDisplayMode function when clicked.

2. `toggleDisplayMode` Function:
* Defines a function named toggleDisplayMode that will handle the logic for toggling between grid and wall display modes.
* You need to implement the logic inside this function to switch between the two display modes based on the current state.

3. Integration with UI:
* When the user clicks the "Toggle Display Mode" button, the toggleDisplayMode function will be invoked, triggering the switch between grid and wall display modes.

This modification enhances the `ImageList` component by providing users with a convenient way to toggle between different display modes for images.