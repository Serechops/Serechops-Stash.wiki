## `StudiosFilter.tsx`

This file contains a React functional component `StudiosFilter` used to filter studios. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React and other custom modules such as `useFindStudiosQuery` and `HierarchicalObjectsFilter`.

2. **StudiosFilter Component**:
   - This component is a wrapper around the `HierarchicalObjectsFilter` component.
   - It fetches studio data based on the provided query using the `useStudioQuery` hook.
   - It passes the fetched studio data along with the criterion and setCriterion functions to the `HierarchicalObjectsFilter` component.

3. **Props**:
   - `criterion`: An object representing the criterion for filtering studios.
   - `setCriterion`: A function triggered when the criterion is updated, taking the updated criterion as a parameter.

4. **useStudioQuery Function**:
   - This function uses the `useFindStudiosQuery` hook to fetch studio data based on the provided query.
   - It sorts the fetched studio data by relevance using the `sortByRelevance` function.
   - The sorted studio data is then mapped to an array of objects containing studio IDs and labels.

5. **Example Usage**:

```jsx
import StudiosFilter from "./StudiosFilter";

// Inside a React component
const initialCriterion = {
  // Initial criterion object
  value: {
    depth: 0, // Initial depth value
    items: [], // Initial selected studio items
    excluded: [], // Initial excluded studio items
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

<StudiosFilter 
  criterion={initialCriterion} 
  setCriterion={handleCriterionChange} 
/>
```

### Explanation:
This will render a hierarchical objects filter specifically designed for studios. Users can search for studios based on the provided criterion, and changes trigger the setCriterion function with updated studio data.