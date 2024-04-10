## `PerformerSubmitButton.tsx`

This file contains a React functional component named `PerformerSubmitButton`.

### Component Overview:
- This component is responsible for rendering a button to submit a performer to a stash box draft.
- It receives a `performer` object as a prop, containing information about the performer.
- Utilizes the `SubmitStashBoxDraft` component to display a modal for selecting stash boxes to submit the performer.

### Props:
- `performer`: Information about the performer.

### State:
- `showDraftModal`: State variable to control the visibility of the stash box draft modal.

### Functionality:
- Renders a button labeled "Submit" that, when clicked, sets `showDraftModal` state to `true`, displaying the stash box draft modal.
- The stash box draft modal (`SubmitStashBoxDraft`) is only rendered if there are stash boxes available (`boxes.length > 0`).
- Passes relevant props to the `SubmitStashBoxDraft` component, including the type of entity (`performer`), available stash boxes, and handlers to control its visibility (`show` and `onHide`).

### Example Usage:
```jsx
<PerformerSubmitButton performer={performerData} />
```

### Explanation:
In this example, the PerformerSubmitButton component is rendered with information about the performer. When clicked, it opens a modal to select stash boxes for submitting the performer.