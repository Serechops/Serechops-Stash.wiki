## `EditGalleriesDialog.tsx`

The `EditGalleriesDialog` component allows users to edit multiple galleries simultaneously. It provides options to update the rating, studio, performers, tags, and organization status of the selected galleries.

- **Props:**
  - `selected: GQL.SlimGalleryDataFragment[]`: An array of selected galleries to be edited.
  - `onClose: (applied: boolean) => void`: A function to close the dialog, triggered when changes are applied or canceled.

- **Component Structure:**
  - The component renders a modal dialog using the `ModalComponent` shared component.
  - It displays form fields for editing various attributes of the selected galleries, such as rating, studio, performers, tags, and organization status.
  - Updates are applied when the user clicks the apply button, triggering the `onSave` function.

- **Functionality:**
  - The component maintains local state for managing form inputs, including rating, studio ID, performer IDs, tag IDs, and organization status.
  - Changes made in the form are reflected in the local state and applied to all selected galleries when the user clicks the apply button.
  - The component utilizes GraphQL mutations (`useBulkGalleryUpdate`) to update galleries with the edited attributes.
  - It displays a loading indicator while the update operation is in progress.
  - The UI provides options for selecting performers and tags using a multi-select component (`MultiSet`), allowing users to add or remove items from the selected list.

**Example:**

```jsx
import React from "react";
import { EditGalleriesDialog } from "./EditGalleriesDialog";

const MyEditGalleriesDialog = () => {
  const selectedGalleries = [...]; // Array of selected galleries
  const handleClose = (applied) => {
    // Handle dialog close event
  };

  return <EditGalleriesDialog selected={selectedGalleries} onClose={handleClose} />;
};

export default MyEditGalleriesDialog;
```

### Explanation:

In this example, the EditGalleriesDialog component is used to edit attributes of multiple galleries simultaneously, with the selected galleries passed as props.
