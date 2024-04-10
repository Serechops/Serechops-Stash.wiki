## `PerformerListTable.tsx`

This file contains a React functional component `PerformerListTable` used to display a table of performers with various attributes. Here's an overview of its structure and functionalities:

1. **Imports**: The file imports necessary modules and components from React, React Intl, React Router, Bootstrap, FontAwesome, and custom utilities.

2. **Component Props**:
   - `performers`: An array of performer data fragments.
   - `selectedIds`: A set containing the IDs of selected performers.
   - `onSelectChange`: A function to handle changes in performer selection.

3. **Helper Functions**:
   - `setRating`: Updates the rating of a performer.
   - `setFavorite`: Updates the favorite status of a performer.

4. **Table Columns Configuration**:
   - Defines various columns for the performer table, including image, name, aliases, gender, rating, age, death date, favorite, country, ethnicity, etc.
   - Each column has a label, default visibility, and a rendering function to display the corresponding performer attribute.

5. **Rendering Functions**:
   - Each rendering function formats a specific performer attribute for display in the table.
   - Examples include formatting for image, name, aliases, gender, rating, age, death date, favorite, etc.

6. **Component Rendering**:
   - The component renders a `ListTable` component, passing the performers data, column configuration, selected IDs, and rendering function as props.
   - The `ListTable` component handles the rendering of the table based on the provided data and configuration.

### Example Usage:

```jsx
import PerformerListTable from "./PerformerListTable";

// Inside a React component
<PerformerListTable performers={performersData} selectedIds={selectedIds} onSelectChange={handleSelectChange} />;
```

### Explanation:
This will render a table of performers with various attributes and functionalities.