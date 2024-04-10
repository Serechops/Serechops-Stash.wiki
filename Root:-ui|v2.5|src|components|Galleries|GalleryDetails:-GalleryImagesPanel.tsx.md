## `GalleryImagesPanel.tsx`

- **Props**:
  - `active`: A boolean indicating whether the gallery panel is active or not.
  - `gallery`: An object containing data about the gallery.

- **Functionality**:
  - The component renders an `ImageList` component which displays a list of images related to the gallery.
  - It provides functionality to filter images based on the current gallery.
  - When images are selected, it allows removing them from the gallery.

- **Components Used**:
  - `ImageList`: This component displays a list of images and provides various functionalities like filtering, sorting, and performing operations on selected images.
  
- **Hooks Used**:
  - `useToast`: This hook provides functionality to show toast notifications.
  - `useIntl`: This hook provides access to internationalization features, allowing the component to display messages in different languages.

- **Functions**:
  - `filterHook`: This function modifies the filter criteria to include the current gallery, ensuring that only images related to the gallery are displayed.
  - `removeImages`: This function handles the removal of selected images from the gallery. It sends a mutation to remove the images and displays toast notifications to indicate the success or failure of the operation.

- **Other Operations**:
  - The component defines an array `otherOperations`, which contains an object representing the operation to remove images from the gallery. This operation is displayed only when images are selected.

- **Icons**:
  - The component uses the `faMinus` icon from the FontAwesome library to represent the action of removing images from the gallery.

### Explanation

This component essentially provides a way to view and manage images associated with a particular gallery, allowing users to filter, select, and perform operations on those images, such as removing them from the gallery.