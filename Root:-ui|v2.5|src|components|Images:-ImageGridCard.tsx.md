## `ImageGridCard.tsx`

The `ImageGridCard.tsx` file contains a React component responsible for rendering a grid of image cards. Each card represents an image and includes features such as selection, preview, and zooming.

1. **Component Props**:
   - `IImageCardGrid` interface defines the props expected by the `ImageGridCard` component.
   - Props include `images` (an array of image data), `selectedIds` (a set of selected image IDs), `zoomIndex` (index indicating the zoom level), `onSelectChange` (callback function invoked when the selection state changes), and `onPreview` (callback function invoked when preview button is clicked).

2. **Rendering Image Cards**:
   - Maps through the array of `images` and renders an `ImageCard` component for each image.
   - Passes necessary props to each `ImageCard`, including `containerWidth`, `image`, `zoomIndex`, `selecting`, `selected`, `onSelectedChanged`, and `onPreview`.

3. **Container Dimensions**:
   - Utilizes the `useContainerDimensions` hook from `"../Shared/GridCard/GridCard"` to dynamically calculate the width of the container holding the grid.
   - The width of the container is passed to each `ImageCard` component as the `containerWidth` prop.

### Example Modification:

Let's say you want to add a button to select all images in the grid. Here's how you can modify the `ImageGridCard` component:

```typescript
import { Button } from "react-bootstrap";

// Inside the ImageGridCard component, before the mapping of images, add the following button:
<Button onClick={selectAllImages}>Select All</Button>

// Add the selectAllImages function:
function selectAllImages() {
  // Implement logic to select all images
}
```

### Explanation:

1. Select All Button:
* Adds a button with the text "Select All" before the mapping of images in the ImageGridCard component.
* The button triggers the selectAllImages function when clicked.

2. `selectAllImages` Function:
* Defines a function named selectAllImages that will handle the logic for selecting all images in the grid.
* You need to implement the logic inside this function to select all images programmatically based on your requirements.

3. Integration with UI:
* When the user clicks the "Select All" button, the selectAllImages function will be invoked, triggering the selection of all images in the grid according to the implemented logic.

This modification enhances the `ImageGridCard` component by adding support for selecting all images in the grid, providing users with a convenient way to perform bulk selection operations.