## `TagsFilter.tsx`

This file contains a React functional component `TagsFilter` used to filter tags. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React and other custom modules such as `useFindTagsQuery` and `HierarchicalObjectsFilter`.

2. **TagsFilter Component**:
   - This component is a wrapper around the `HierarchicalObjectsFilter` component.
   - It fetches tag data based on the provided query using the `useTagQuery` hook.
   - It passes the fetched tag data along with the criterion and setCriterion functions to the `HierarchicalObjectsFilter` component.

3. **Props**:
   - `criterion`: An object representing the criterion for filtering tags.
   - `setCriterion`: A function triggered when the criterion is updated, taking the updated criterion as a parameter.

4. **useTagQuery Function**:
   - This function uses the `useFindTagsQuery` hook to fetch tag data based on the provided query.
   - It sorts the fetched tag data by relevance using the `sortByRelevance` function.
   - The sorted tag data is then mapped to an array of objects containing tag IDs and labels.

5. **Example Usage**:

```jsx
import TagsFilter from "./TagsFilter";

// Inside a React component
const initialCriterion = {
  // Initial criterion object
  value: {
    depth: 0, // Initial depth value
    items: [], // Initial selected tag items
    excluded: [], // Initial excluded tag items
  },
  modifier: "Equals", // Initial modifier for filtering
  criterionOption: {
    // Initial criterion options
    modifierOptions: ["Equals", "NotEquals", "Includes", "Excludes"], // Modifier options
  },
};

const handleCriterionChange = (updatedCriterion) => {
  console.log("Updated criterion:", updatedCriterion);
};

<TagsFilter 
  criterion={initialCriterion} 
  setCriterion={handleCriterionChange} 
/>
```

### Explanation:
This will render a hierarchical objects filter specifically designed for tags. Users can search for tags based on the provided criterion, and changes trigger the setCriterion function with updated tag data.