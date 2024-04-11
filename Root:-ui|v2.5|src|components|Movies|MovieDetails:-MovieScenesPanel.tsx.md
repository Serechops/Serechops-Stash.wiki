## `MovieScenesPanel.tsx`

This file contains the `MovieScenesPanel` component, which is responsible for displaying scenes associated with a movie. Below is an overview of its structure and functionality:

### Component Overview

The `MovieScenesPanel` component is a functional component that renders a list of scenes associated with a movie. Here's a breakdown of its functionality:

- **Props**:
  - `active`: A boolean value indicating whether the component is active or not.
  - `movie`: Data of type `GQL.MovieDataFragment` representing the movie whose scenes are to be displayed.

- **Filter Hook**:
  - Defines a filter hook function (`filterHook`) used to modify the filter criteria based on the selected movie. It ensures that scenes associated with the selected movie are displayed.

- **Rendering**:
  - Renders a `SceneList` component, passing the `filterHook` function, default sort criteria, and an `alterQuery` flag as props. The `SceneList` component displays scenes based on the provided filter criteria.

- **Conditional Rendering**:
  - Conditionally renders the `SceneList` component only if the `movie` prop is valid and contains an `id`.

### Explanation:

The `MovieScenesPanel` component enhances the movie details view by providing a list of scenes associated with the selected movie. It dynamically modifies the filter criteria to ensure that only scenes belonging to the selected movie are displayed.

### Example Usage:

```jsx
import React from "react";
import { MovieScenesPanel } from "./MovieScenesPanel";

const MovieDetailsPage = ({ movie }) => {
  return (
    <div>
      <h1>{movie.name} Scenes</h1>
      <MovieScenesPanel active={true} movie={movie} />
    </div>
  );
};

export default MovieDetailsPage;
```

### Explanation:
In the example above, the MovieScenesPanel component is used within a movie details page to display scenes associated with the selected movie. The active prop is set to true to indicate that the component is active, and the movie prop is passed with the movie data to display its scenes.