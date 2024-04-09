## `SubmitDraft.tsx`

This file implements a React component `SubmitStashBoxDraft` responsible for submitting draft content to a stash box. It is primarily used in scenarios where users want to submit draft scenes or performer data to a stash box.

## Modifying the Component:

### Example Scenario:
Let's say we want to extend the functionality of `SubmitStashBoxDraft` to support multiple types of entities beyond scenes and performers. We also want to enhance the user interface by adding validation checks before submitting the draft.

### Modification Steps:
1. **Modify Props Interface:**
   - Update the `IProps` interface to include additional entity types and any new data required for validation.

2. **Extend Submission Logic:**
   - Expand the `doSubmit` and `onSubmit` functions to handle the submission process for the new entity types. This may involve creating new mutation functions or updating existing ones.

3. **Enhance User Interface:**
   - Implement input validation checks within the `renderContents` function to ensure that users provide all necessary information before submitting the draft. This could include validating form fields or checking for required data.

4. **Customize Footer Buttons:**
   - Customize the footer buttons in the `getFooterProps` function to provide clear options for submitting drafts or updating existing drafts based on the selected entity type.

5. **Improve Error Handling:**
   - Enhance error handling mechanisms to provide informative error messages to users in case of submission failures or validation errors.

6. **Test the Modifications:**
   - Thoroughly test the modified component with various use cases to ensure that the new functionality works as expected and that the user interface remains intuitive.

### Example Code Changes:
Here's an overview of the code changes required for the modifications:

```tsx
// Step 1: Modify Props Interface
interface IProps {
  type: "scene" | "performer" | "customEntity";
  entity: Pick<
    GQL.SceneDataFragment | GQL.PerformerDataFragment | GQL.CustomEntityDataFragment,
    "id" | "stash_ids"
  >;
  // Include additional properties for validation or customization
  boxes: Pick<GQL.StashBox, "name" | "endpoint">[];
  show: boolean;
  onHide: () => void;
}

// Step 2: Extend Submission Logic
async function doSubmit() {
  if (type === "scene") {
    // Existing logic for scene submission
  } else if (type === "performer") {
    // Existing logic for performer submission
  } else if (type === "customEntity") {
    // New logic for custom entity submission
  }
}

// Step 3: Enhance User Interface
function renderContents() {
  if (error !== undefined) {
    // Existing error rendering
  } else if (reviewUrl !== undefined) {
    // Existing success rendering
  } else {
    // Add input validation checks and form enhancements
  }
}

// Step 4: Customize Footer Buttons
function getFooterProps() {
  // Customize footer buttons based on the selected entity type
}
```

### Explanation

By following these steps and making the necessary modifications, we can extend the functionality of SubmitStashBoxDraft to accommodate new entity types and improve the user experience.