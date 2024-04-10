## `MovieCard.tsx`

This file contains a React component called `MovieCard`, which represents a card displaying information about a movie.

### 1. **Imports**:
   - Various modules and components are imported from React, react-bootstrap, and other project-specific files.
   - Utility functions for calculating card width and screen detection are imported from `GridCard` and `ScreenUtils` respectively.

### 2. **Props**:
   - `movie`: A `GQL.MovieDataFragment` object representing the movie to be displayed.
   - `containerWidth`: The width of the container where the card is rendered.
   - `sceneIndex`: An optional number representing the scene index of the movie.
   - `selecting`: A boolean indicating whether the card is in a selecting state.
   - `selected`: A boolean indicating whether the card is selected.
   - `onSelectedChanged`: A function triggered when the selection state of the card changes, taking the new selection state and shift key status as parameters.

### 3. **MovieCard Component**:
   - This component renders a card displaying information about a movie.
   - It dynamically calculates the card width based on the container width and screen size.
   - The `maybeRenderSceneNumber` function conditionally renders the scene number if available.
   - The `maybeRenderScenesPopoverButton` function conditionally renders a button to display the number of scenes as a popover.
   - The `maybeRenderPopoverButtonGroup` function conditionally renders the popover button group containing scene information.
   - The component utilizes the `GridCard` component to render the card layout, including the movie image, title, details, and popover buttons.

### Example Usage:

```jsx
import { MovieCard } from "./MovieCard";

// Inside a React component
<MovieCard 
  movie={{ id: 1, name: "Movie 1", date: "2024-04-09", synopsis: "Movie synopsis", rating100: 80, front_image_path: "/path/to/image.jpg", scenes: [{ id: 1, name: "Scene 1" }, { id: 2, name: "Scene 2" }] }} 
  containerWidth={500} 
  sceneIndex={1} 
  selecting={false} 
  selected={true} 
  onSelectedChanged={(selected, shiftKey) => console.log("Selected:", selected, "Shift key:", shiftKey)} 
/>
```

### Explanation:
This example renders a movie card displaying information about a movie, including its image, title, release date, synopsis, rating banner, and scene information. The card is rendered with specific width constraints, and the selection state can be toggled.