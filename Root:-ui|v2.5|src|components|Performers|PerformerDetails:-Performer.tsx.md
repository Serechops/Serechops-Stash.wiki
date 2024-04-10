## `Performer.tsx`

This file contains several React functional components related to rendering performer details and managing performer-related functionalities.

### `PerformerPage` Component:
- This component renders the main content of a performer page.
- It receives the `performer` object and an optional `tabKey`.
- The component manages editing state, image display, tab navigation, and other performer-related actions.
- It renders performer details, tabs for scenes, galleries, images, movies, and appears with panel.
- Allows editing performer details, deleting a performer, toggling favorite status, and more.

### `PerformerLoader` Component:
- This component acts as a loader for the `PerformerPage` component.
- It fetches performer data based on the provided performer ID.
- Renders loading indicator, error message, or redirects to the default tab if an invalid tab is provided.

### Other Helper Functions and Hooks:
- Various helper functions and hooks are used within the `Performer.tsx` file to manage state, handle user actions, and fetch performer data.

### Props:
- `performer`: Information about the performer.
- `tabKey`: Optional key indicating the active tab.

### State:
- Manages editing state, collapsed state, image state, encoding image state, and more within the `PerformerPage` component.

### Functionality:
- Handles editing performer details, including saving, deleting, and auto-tagging.
- Manages tab navigation and renders different panels based on the selected tab.
- Provides functionality for toggling favorite status, setting rating, and displaying clickable icons for external links.

### Example Usage:
```jsx
<PerformerLoader />
```

### Explanation:
In this example, the PerformerLoader component is used to load and render performer details based on the performer ID. It handles loading, errors, and tab navigation.