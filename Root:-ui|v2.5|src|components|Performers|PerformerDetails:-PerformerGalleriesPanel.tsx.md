## `PerformerGalleriesPanel.tsx`

This file defines a React functional component called `PerformerGalleriesPanel`, which is responsible for displaying galleries related to a performer.

### Component Props:

- `active`: Boolean indicating whether the panel is active.
- `performer`: Data of the performer for whom galleries are displayed.

### Component Structure and Functionality:

1. **Imports**:
   - The file imports necessary modules and components from React and custom utilities.

2. **Props**:
   - `active`: Indicates whether the panel is active or not.
   - `performer`: Contains data of the performer for whom galleries are displayed.

3. **Filter Hook**:
   - `usePerformerFilterHook` is called with the performer data to get a filter hook for galleries related to the performer.

4. **Gallery Display**:
   - The component renders a `GalleryList` component.
   - It passes the `filterHook` obtained from the performer to filter the galleries.
   - The `alterQuery` prop is set based on the `active` prop to control whether the query for galleries should be altered.

### Example Usage:

To use the `PerformerGalleriesPanel` component:

```jsx
<PerformerGalleriesPanel active={true} performer={performerData} />
```