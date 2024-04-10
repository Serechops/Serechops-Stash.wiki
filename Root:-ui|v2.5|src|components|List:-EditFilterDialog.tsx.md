## `EditFilterDialog.tsx`

The `EditFilterDialog.tsx` file contains a React functional component responsible for rendering a modal dialog used to edit filter criteria in the application. It allows users to add, remove, and modify filter criteria based on various options.

1. **CriterionOptionList Component**:
   - Renders a list of available filter options in an accordion format.
   - Allows users to select a filter option, which triggers the display of the corresponding criterion editor.
   - Provides functionality to remove and pin filter options.

2. **EditFilterDialog Component**:
   - Displays the modal dialog for editing filter criteria.
   - Handles user interactions such as searching for filter options, selecting filter criteria, removing criteria, and applying changes.
   - Contains a search input field for filtering available filter options.
   - Shows the selected filter criteria as tags for easy reference.
   - Provides buttons to cancel, apply, and clear all filter criteria.

3. **Functionalities**:
   - The dialog dynamically updates based on user interactions, such as selecting filter options and modifying criteria.
   - Users can search for filter options using the search input field.
   - Filter options are categorized and displayed in an accordion format for easy navigation.
   - Selected filter criteria are displayed as tags, allowing users to easily see and modify them.
   - Users can remove individual filter criteria or clear all criteria at once.
   - The dialog provides buttons to apply or cancel changes made to the filter criteria.

### Example Modification:

Suppose you want to add a new functionality to toggle the visibility of the filter dialog. You can modify the `EditFilterDialog.tsx` file to include a toggle button that shows or hides the dialog based on user interactions.

```typescript
// Inside the EditFilterDialog component
const [showDialog, setShowDialog] = useState(false);

<Button onClick={() => setShowDialog(!showDialog)}>
  {showDialog ? "Hide Dialog" : "Show Dialog"}
</Button>

{showDialog && (
  <Modal show onHide={() => onCancel()} className="edit-filter-dialog">
    {/* Existing modal content */}
  </Modal>
)}
```

### Explanation:

This modification adds a button to toggle the visibility of the filter dialog. When clicked, the dialog will either show or hide based on its current visibility state.