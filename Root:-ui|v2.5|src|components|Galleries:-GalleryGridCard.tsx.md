## `GalleryGridCard.tsx`

The `GalleryCardGrid` component is responsible for rendering a grid of gallery cards. It takes an array of `SlimGalleryDataFragment` objects as input and generates individual `GalleryCard` components for each gallery in the grid.

- **Props:**
  - `galleries`: An array of `SlimGalleryDataFragment` objects representing the galleries to be displayed in the grid.
  - `selectedIds`: A `Set` containing the IDs of selected galleries.
  - `zoomIndex`: A number representing the zoom level of the grid.
  - `onSelectChange`: A function triggered when the selection status of a gallery changes.

- **Functionality:**
  - The component utilizes the `useContainerDimensions` hook to determine the width of the grid container dynamically.
  - It maps over the array of gallery data and renders a `GalleryCard` component for each gallery.
  - Each `GalleryCard` component receives the necessary props, including the gallery data, container width, zoom index, selection status, and a callback function for handling selection changes.
  - The grid layout is responsive, and the width of each card adjusts based on the width of the container and the zoom index.

**Example:**

```jsx
import React, { useState } from "react";
import { GalleryCardGrid } from "./GalleryCardGrid";

const MyGalleryGrid = () => {
  const [selectedIds, setSelectedIds] = useState(new Set<string>());
  const galleriesData = [
    // Array of SlimGalleryDataFragment objects
    // Each object represents data for a gallery
  ];
  const zoomIndex = 1; // Zoom level of the grid

  const handleSelectChange = (id, selected, shiftKey) => {
    if (shiftKey) {
      // Handle multiple selection
      const updatedSelectedIds = new Set(selectedIds);
      if (selected) {
        updatedSelectedIds.add(id);
      } else {
        updatedSelectedIds.delete(id);
      }
      setSelectedIds(updatedSelectedIds);
    } else {
      // Handle single selection
      setSelectedIds(new Set(selected ? [id] : []));
    }
  };

  return (
    <GalleryCardGrid
      galleries={galleriesData}
      selectedIds={selectedIds}
      zoomIndex={zoomIndex}
      onSelectChange={handleSelectChange}
    />
  );
};

export default MyGalleryGrid;
```

### Explanation:

In this example, the GalleryCardGrid component is used to render a grid of gallery cards with sample data. It also demonstrates how to manage the selection state of the gallery cards.
