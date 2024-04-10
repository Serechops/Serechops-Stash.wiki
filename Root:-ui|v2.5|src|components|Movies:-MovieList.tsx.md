## `MovieList.tsx`

This file contains a React component called `MovieList`, which represents a list of movies.

### 1. **Imports**:
   - The file imports necessary modules and components from React, project-specific files, and external libraries such as `lodash-es` and `mousetrap`.
   - Components like `MovieCardGrid`, `ExportDialog`, and `DeleteEntityDialog` are imported for rendering movie cards, export dialog, and delete entity dialog, respectively.

### 2. **Props**:
   - `filterHook`: A function to hook into the filtering mechanism of the list. It takes a `ListFilterModel` as input and returns a modified `ListFilterModel`.
   - `alterQuery`: A boolean flag indicating whether to allow alterations to the query.
   
### 3. **MovieList Component**:
   - This component renders a list of movies based on the provided data.
   - It manages state for the export dialog (`isExportDialogOpen` and `isExportAll`) using `useState` hook.
   - Keybindings for viewing random movies are added using the `Mousetrap` library.
   - It contains functions for handling export operations (`onExport` and `onExportAll`) and for rendering content (`renderContent`).
   - The content is rendered based on the display mode (grid or list) specified in the filter.
   - Edit and delete dialogs for selected movies are rendered using the `EditMoviesDialog` and `DeleteEntityDialog` components, respectively.
   
### Example Usage:

```jsx
import { MovieList } from "./MovieList";

// Inside a React component
<MovieList 
  filterHook={(filter) => filter} 
  alterQuery={true} 
/>
```

### Explanation:
This example renders a list of movies with options for exporting, editing, and deleting movies. The filterHook allows customization of the filter mechanism, and alterQuery enables alterations to the query. Various operations like viewing random movies and exporting are provided, and dialogs for editing and deleting movies are included.