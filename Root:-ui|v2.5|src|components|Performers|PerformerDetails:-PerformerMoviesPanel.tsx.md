## `PerformerMoviesPanel.tsx`

This file defines a React functional component called `PerformerMoviesPanel`, which is responsible for displaying movies related to a performer.

### Component Props:

- `active`: Boolean indicating whether the panel is active.
- `performer`: Data of the performer for whom movies are displayed.

### Component Structure and Functionality:

1. **Imports**:
   - The file imports necessary modules and components from React and custom utilities.

2. **Props**:
   - `active`: Indicates whether the panel is active or not.
   - `performer`: Contains data of the performer for whom movies are displayed.

3. **Filter Hook**:
   - `usePerformerFilterHook` is called with the performer data to get a filter hook for movies related to the performer.

4. **Movie Display**:
   - The component renders a `MovieList` component.
   - It passes the `filterHook` obtained from the performer to filter the movies.
   - The `alterQuery` prop is set based on the `active` prop to control whether the query for movies should be altered.

### Example Usage:

To use the `PerformerMoviesPanel` component:

```jsx
<PerformerMoviesPanel active={true} performer={performerData} />
```

### Explanation:
In this example, performerData is the data of the performer for whom movies are to be displayed, and active is set to true to make the panel active.