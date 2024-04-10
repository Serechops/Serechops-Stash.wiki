## `Scenes.tsx`

This file contains components and routes related to scenes management.

### Components:

1. **SceneList**:
   - Lazily imports the `SceneList` component.
   - Renders the `SceneList` component with a specified persistence level.

2. **SceneMarkers**:
   - Lazily imports the `SceneMarkerList` component.
   - Uses `useTitleProps` hook to set title properties.
   - Renders the `SceneMarkerList` component wrapped with `Helmet` for setting title metadata.

### Routes:

1. **SceneRoutes**:
   - Lazily imports components related to scenes management.
   - Uses `useTitleProps` hook to set title properties.
   - Sets up routes using `Switch` and `Route` from `react-router-dom`.
     - `/scenes`: Renders `Scenes` component.
     - `/scenes/markers`: Renders `SceneMarkers` component.
     - `/scenes/new`: Renders `SceneCreate` component.
     - `/scenes/:id`: Renders `Scene` component for a specific scene.

### Hooks:

- **useScrollToTopOnMount**:
  - Scrolls to the top of the page when the component mounts.
  
- **useTitleProps**:
  - Used for setting title properties dynamically.

```jsx
// Example Usage:
import React from "react";
import { Helmet } from "react-helmet";
import { useTitleProps } from "src/hooks/title";
import { useScrollToTopOnMount } from "src/hooks/scrollToTop";

const SceneMarkers: React.FC = () => {
  useScrollToTopOnMount();

  const titleProps = useTitleProps({ id: "markers" });
  return (
    <>
      <Helmet {...titleProps} />
      <SceneMarkerList />
    </>
  );
};
```

This example demonstrates how to use the useTitleProps hook to dynamically set title properties for a component.

### Example Modification:

Suppose you want to enhance the `SceneMarkers` component to display additional information about each scene marker.

```jsx
// Inside the render method of SceneMarkerList component:

{markerList.map(marker => (
  <div key={marker.id}>
    <p>Title: {marker.title}</p>
    <p>Description: {marker.description}</p>
    {/* Add more information as needed */}
  </div>
))}
```
### Explanation:

This modification enhances the `SceneMarkers` component by providing additional information about each scene marker. It improves the user experience by displaying relevant details such as title and description alongside the scene markers, allowing users to better understand the content.
