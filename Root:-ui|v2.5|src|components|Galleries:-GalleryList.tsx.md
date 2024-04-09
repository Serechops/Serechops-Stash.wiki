## `GalleryList.tsx`

The `GalleryList` component is responsible for displaying a list of galleries based on various display modes such as grid, list, or wall. It also provides functionalities like exporting galleries and viewing a random gallery.

- **Props:**
  - `filterHook`: A function to apply additional filtering to the gallery list.
  - `persistState`: Specifies the persistence level of the component's state.
  - `alterQuery`: Indicates whether to alter the GraphQL query.
  
- **Functionality:**
  - It uses the `GalleryItemList` component to fetch and display the list of galleries.
  - The `GalleryItemList` component is configured with options for zooming, selection, and other operations like editing and deleting galleries.
  - The component defines functions like `viewRandom`, `onExport`, and `onExportAll` to handle specific user actions such as viewing a random gallery or exporting galleries.
  - The `renderContent` function is responsible for rendering the galleries based on the selected display mode (grid, list, or wall). It also handles rendering the export dialog if needed.
  - Additional functionality includes rendering edit and delete dialogs for selected galleries.

**Example:**

```jsx
import React from "react";
import { GalleryList } from "./GalleryList";

const MyGalleryList = () => {
  return <GalleryList />;
};

export default MyGalleryList;
```
### Explanation:

In this example, the GalleryList component is used to display a list of galleries. It fetches the gallery data and provides various display options and functionalities.