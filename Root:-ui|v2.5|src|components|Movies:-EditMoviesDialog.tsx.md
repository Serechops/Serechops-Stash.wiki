## `EditMoviesDialog.tsx`

This file contains a React component called `EditMoviesDialog`, which is used to edit multiple movie entries simultaneously.

### 1. **Imports**:
   - Various modules and components are imported from React, react-bootstrap, and other project-specific files.
   - Functions for updating movies in bulk and displaying toast notifications are imported from `StashService` and `Toast` hooks respectively.
   - Utility functions for form rendering and extracting aggregate values are imported from `FormUtils` and `bulkUpdate` respectively.

### 2. **Props**:
   - `selected`: An array of `GQL.MovieDataFragment` representing the movies to be edited.
   - `onClose`: A function triggered when the dialog is closed, taking a boolean indicating whether changes were applied as a parameter.

### 3. **EditMoviesDialog Component**:
   - This component renders a modal dialog for editing multiple movie entries.
   - It maintains state for rating, studio ID, and director using React hooks.
   - The `getMovieInput` function constructs an object containing updated movie data based on user inputs.
   - The `onSave` function triggers the bulk update of movies and displays success or error toast messages accordingly.
   - The `useEffect` hook updates state when the `selected` prop changes, ensuring consistency with the initially selected movies.
   - The `render` function renders the modal dialog with form fields for editing rating, studio, and director.

### Example Usage:

```jsx
import { EditMoviesDialog } from "./EditMoviesDialog";

// Inside a React component
<EditMoviesDialog 
  selected={[
    { id: 1, name: "Movie 1", rating100: 75, studio: { id: "1", name: "Studio 1" }, director: "Director 1" },
    { id: 2, name: "Movie 2", rating100: 80, studio: { id: "2", name: "Studio 2" }, director: "Director 2" },
    // Additional movie objects...
  ]} 
  onClose={(applied) => console.log("Changes applied:", applied)} 
/>
```

### Explanation:
This example renders a modal dialog for editing multiple movies at once. Users can modify the rating, studio, and director fields for the selected movies. Upon applying changes, the onClose callback is triggered with a boolean indicating whether changes were applied.