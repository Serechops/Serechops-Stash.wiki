## `Movies.tsx`

This file contains components related to managing movies, including listing movies, creating a new movie, and displaying movie details.

### 1. **Imports**:
   - Necessary modules and components from React, React Router DOM, React Helmet, and custom hooks like `useScrollToTopOnMount` and `useTitleProps` are imported.

### 2. **Movies Component**:
   - This component, `Movies`, is a functional component that serves as the entry point for managing movies.
   - It utilizes the `useScrollToTopOnMount` hook to scroll to the top of the page when mounted.
   - It renders the `MovieList` component, which displays a list of movies.

### 3. **MovieRoutes Component**:
   - `MovieRoutes` is another functional component responsible for defining routes related to movies.
   - It uses the `useTitleProps` hook to set title properties for Helmet, which manages document head attributes.
   - Inside the `Switch` component from React Router DOM, it defines three routes:
     - **Exact path `/movies`**: Renders the `Movies` component.
     - **Exact path `/movies/new`**: Renders the `MovieCreate` component for creating a new movie.
     - **Dynamic path `/movies/:id/:tab?`**: Renders the `Movie` component for displaying movie details, with an optional `tab` parameter.
     
### Example Usage:

```jsx
import MovieRoutes from "./Movies";

// Inside a React component or a router configuration
<MovieRoutes />
```

### Explanation:
This example sets up routes for managing movies within a React application. It includes routes for listing movies, creating a new movie, and displaying movie details. When navigating to different movie-related URLs, the corresponding components are rendered, allowing users to view and interact with movie-related functionalities.