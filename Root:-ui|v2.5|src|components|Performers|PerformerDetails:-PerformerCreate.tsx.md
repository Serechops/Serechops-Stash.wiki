## `PerformerCreate.tsx`

This file contains a React functional component responsible for creating a new performer.

### `PerformerCreate` Component:
- This component renders a form to create a new performer.
- It utilizes hooks such as `useToast`, `useHistory`, `useIntl`, and `useLocation`.
- The component maintains state for the performer's image and encoding status.
- It retrieves the performer name from the query parameters in the URL.
- Utilizes the `usePerformerCreate` hook to create a new performer.
- Renders a performer image container, performer image, and performer edit panel.

### Functionality:
- Renders a form to create a new performer.
- Retrieves the performer name from the query parameters in the URL.
- Handles the submission of the form to create a new performer.
- Displays loading indicators while encoding the image.
- Redirects to the newly created performer's page upon successful creation.
- Displays success toast upon successful creation.

### Example Usage:
```jsx
<PerformerCreate />
```

### Explanation:
In this example, the PerformerCreate component is used to render a form for creating a new performer.