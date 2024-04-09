## `GalleryListTable.tsx`

The `GalleryListTable` component is responsible for displaying galleries in a table format with various columns such as cover image, title, date, rating, etc. Each column can be customized to display specific information about each gallery.

- **Props:**
  - `galleries`: An array of `SlimGalleryDataFragment` objects representing the galleries to be displayed.
  - `selectedIds`: A set containing the IDs of the selected galleries.
  - `onSelectChange`: A function to handle changes in the selection of galleries.

- **Functionality:**
  - The component defines several functions (`CoverImageCell`, `TitleCell`, `DateCell`, etc.) to render different cells in the table, each representing a specific piece of information about a gallery.
  - It defines an interface `IColumnSpec` to specify the properties of each column, such as its value, label, default visibility, and a render function to customize its content.
  - The `useTableColumns` hook is used to manage the visibility of columns in the table and save the user's preferences.
  - The `renderCell` function dynamically renders the content of each cell based on the specified render function for the corresponding column.
  - The component uses the `ListTable` component to render the table with the specified columns, allowing users to select galleries and customize the display of columns.

**Example:**

```jsx
import React from "react";
import { GalleryListTable } from "./GalleryListTable";

const MyGalleryListTable = () => {
  const galleries = []; // Array of SlimGalleryDataFragment objects
  const selectedIds = new Set(); // Set of selected gallery IDs
  
  const handleSelectChange = (id, selected, shiftKey) => {
    // Handle selection change
  };

  return (
    <GalleryListTable
      galleries={galleries}
      selectedIds={selectedIds}
      onSelectChange={handleSelectChange}
    />
  );
};

export default MyGalleryListTable;
```

### Explanation:

In this example, the GalleryListTable component is used to display galleries in a table format. It receives galleries data, selected gallery IDs, and a handler function for selection change as props.