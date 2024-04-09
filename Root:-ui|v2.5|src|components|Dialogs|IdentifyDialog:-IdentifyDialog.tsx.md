## `IdentifyDialog.tsx`

This file contains a component responsible for displaying a dialog for identifying metadata.

## `IdentifyDialog` Component:

### Props:
- `selectedIds`: An array of selected scene IDs.
- `onClose`: Function to close the dialog.

### Description:
- This component renders a dialog for identifying metadata for selected scenes.
- It allows users to specify sources, options, and paths for identifying metadata.
- Users can edit sources, set default options, and view the manual for assistance.
- The component provides buttons to trigger identification, cancel the operation, and set default options.

#### Example of Modification:
```jsx
<IdentifyDialog
  selectedIds={selectedSceneIds}
  onClose={() => handleClose()}
/>
```

### Explanation:

In this example, selectedSceneIds represents an array of selected scene IDs. The handleClose function is called when the user closes the dialog.
