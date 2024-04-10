## `MovieCardGrid.tsx`

This file contains a React component called `MovieCardGrid`, which represents a grid layout of movie cards.

### 1. **Imports**:
   - The file imports the necessary modules and components from React and project-specific files.
   - The `MovieCard` component is imported to render individual movie cards.
   - The `useContainerDimensions` hook is imported from `GridCard` to dynamically calculate the container width.

### 2. **Props**:
   - `movies`: An array of `GQL.MovieDataFragment` representing the movies to be displayed.
   - `selectedIds`: A set containing the IDs of selected movies.
   - `onSelectChange`: A function triggered when the selection state of a movie card changes, taking the movie ID, new selection state, and shift key status as parameters.

### 3. **MovieCardGrid Component**:
   - This component renders a grid layout of movie cards.
   - It uses the `useContainerDimensions` hook to dynamically calculate the width of the container where the movie cards are rendered.
   - It iterates over the `movies` array and renders a `MovieCard` component for each movie.
   - Each `MovieCard` component receives props such as `containerWidth`, `movie`, `selecting`, `selected`, and `onSelectedChanged`.

### Example Usage:

```jsx
import { MovieCardGrid } from "./MovieCardGrid";

// Inside a React component
<MovieCardGrid 
  movies={[
    { id: "1", name: "Movie 1", date: "2024-04-09", synopsis: "Movie synopsis 1", rating100: 80, front_image_path: "/path/to/image1.jpg", scenes: [] },
    { id: "2", name: "Movie 2", date: "2024-04-10", synopsis: "Movie synopsis 2", rating100: 75, front_image_path: "/path/to/image2.jpg", scenes: [] },
    // More movie objects...
  ]} 
  selectedIds={new Set(["1"])} 
  onSelectChange={(id, selected, shiftKey) => console.log("Selected movie:", id, "Selected:", selected, "Shift key:", shiftKey)} 
/>
```

### Explanation:
This example renders a grid layout of movie cards based on the provided movie data. Each movie card displays information about a movie, and the selection state can be toggled. The onSelectChange function is called when the selection state of a movie card changes.