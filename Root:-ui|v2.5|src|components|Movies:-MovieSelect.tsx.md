## `MovieSelect.tsx`

This file contains two React components: `MovieSelect` and `MovieIDSelect`. These components are used for selecting movies from a list and are implemented using the `react-select` library for dropdown functionality.

### 1. **Imports**:
   - Various modules and components are imported from React, `react-select`, and other project-specific files.
   - Functions for querying movie data and creating movies are imported from `StashService`.

### 2. **Props**:
   - **For `MovieSelect`**:
     - `IFilterProps`: Props related to filtering functionality.
     - `IFilterValueProps<Movie>`: Props related to filtering by movie values.
     - `hoverPlacement`: Optional prop determining the placement of hover.
     - `excludeIds`: Optional array of movie IDs to exclude from the selection.

   - **For `MovieIDSelect`**:
     - `IFilterProps`: Props related to filtering functionality.
     - `IFilterIDProps<Movie>`: Props related to filtering by movie IDs.

### 3. **MovieSelect Component**:
   - This component handles the selection of movies.
   - It loads movie options based on user input using `loadMovies` function.
   - Users can create new movies via the dropdown if enabled.
   - It renders customized components for options, multi-value labels, and single value labels.
   
### 4. **MovieIDSelect Component**:
   - This component wraps `MovieSelect` and manages selected movie IDs.
   - It loads movie data based on provided movie IDs and updates the selection accordingly.

### Example Usage:

```jsx
import { MovieIDSelect } from "./MovieSelect";

// Inside a React component
<MovieIDSelect 
  ids={["1", "2", "3"]} 
  onSelect={(selectedMovies) => console.log("Selected movies:", selectedMovies)} 
/>
```

### Explanation:
This example renders a dropdown for selecting movies based on their IDs. When movies are selected, their IDs are passed to the onSelect callback function for further processing.