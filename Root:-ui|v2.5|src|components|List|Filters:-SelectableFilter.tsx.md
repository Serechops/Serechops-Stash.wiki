## `SelectableFilter.tsx`

This file contains a set of React functional components related to filtering selectable objects. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-bootstrap, and other custom components.

2. **SelectableFilter Component**:
   - This component is responsible for rendering a filterable list of selectable objects.
   - It includes a search input field to filter objects based on user input.
   - It displays selected objects and provides options to include or exclude objects from the filter.
   - Users can select objects by clicking on them, and selected objects are displayed with an option to remove them from the selection.
   - Users can also exclude selected objects, and excluded objects are displayed separately with an option to include them back.

3. **ObjectsFilter Component**:
   - This component is a wrapper around the `SelectableFilter` component.
   - It manages the state related to filtering objects, including the query input, query results, selected objects, and excluded objects.
   - It provides functions to handle selecting and unselecting objects.

4. **HierarchicalObjectsFilter Component**:
   - This component extends the functionality of the `ObjectsFilter` component for hierarchical filters.
   - It adds options to include sub-studios, parent tags, or sub-tags based on the criterion's type.
   - Users can specify the depth of the hierarchy to include in the filter.

5. **Example Usage**:

```jsx
import { ObjectsFilter } from "./SelectableFilter";

// Inside a React component
const initialCriterion = {
  // Initial criterion object
  value: {
    items: [], // Initial selected objects
    excluded: [], // Initial excluded objects
  },
  modifier: "Equals", // Initial modifier for filtering
  criterionOption: {
    // Initial criterion options
    modifierOptions: ["Excludes", "NotEquals"], // Modifier options
    type: "tags", // Type of objects to filter
  },
};

const handleCriterionChange = (updatedCriterion) => {
  console.log("Updated criterion:", updatedCriterion);
};

<ObjectsFilter 
  criterion={initialCriterion} 
  setCriterion={handleCriterionChange} 
  useResults={useResultsQuery} 
/>
```

### Explanation:
This will render a filterable list of objects based on the provided criterion. Users can search for objects, select them, exclude them, or specify hierarchy depth for hierarchical filters.