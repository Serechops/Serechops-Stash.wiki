## `DeleteGalleriesDialog.tsx`

The `DeleteGalleriesDialog` component is a modal dialog used to confirm the deletion of one or more galleries. It allows users to choose whether to delete associated files and generated supporting files.

- **Props:**
  - `selected: GQL.SlimGalleryDataFragment[]`: An array of selected galleries to be deleted.
  - `onClose: (confirmed: boolean) => void`: A function to handle the dialog closing event, indicating whether the deletion was confirmed.

- **Component Structure:**
  - The component renders a modal dialog using the `ModalComponent` component.
  - It displays a header indicating the number of galleries selected for deletion.
  - The body of the dialog contains a message describing the deletion action and options to delete associated files and generated supporting files.
  - If files are selected to be deleted, an alert is shown listing the files to be deleted.
  - The dialog provides checkboxes to toggle the deletion of associated files and generated supporting files.
  - Two checkboxes are rendered using `Form.Check` from `react-bootstrap`.

- **Event Handling:**
  - Clicking the delete button triggers the `onDelete` function, which initiates the deletion process for the selected galleries.
  - Changes to the checkbox options for file deletion and generated file deletion are handled by updating state variables (`deleteFile` and `deleteGenerated`).

**Example:**

```jsx
import React from "react";
import { DeleteGalleriesDialog } from "./DeleteGalleriesDialog";
import { SlimGalleryDataFragment } from "./types"; // Assuming the type definition file exists

const MyComponent = () => {
  const selectedGalleries: SlimGalleryDataFragment[] = [
    { id: "1", /* other properties */ },
    { id: "2", /* other properties */ },
    // Add more selected galleries as needed
  ];

  const handleClose = (confirmed) => {
    if (confirmed) {
      // Deletion confirmed, handle accordingly
      console.log("Galleries deleted successfully.");
    } else {
      // Deletion cancelled
      console.log("Deletion cancelled.");
    }
  };

  return (
    <DeleteGalleriesDialog selected={selectedGalleries} onClose={handleClose} />
  );
};

export default MyComponent;
```

### Explanation:

In this example, the DeleteGalleriesDialog component is used to confirm the deletion of selected galleries. Upon closure of the dialog, the handleClose function is called to handle the confirmation status.