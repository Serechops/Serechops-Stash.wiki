## `PerformersFilter.tsx`

This file contains a React functional component `PerformersFilter` used to filter performers based on a search query. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React and other modules specific to the application.

2. **Props**:
   - `criterion`: An object representing the performers criterion to be filtered.
   - `setCriterion`: A function used to set the performers criterion.

3. **`usePerformerQuery` Hook**:
   - This custom hook utilizes the `useFindPerformersQuery` hook from GraphQL to fetch performers based on a search query.
   - It takes a `query` parameter and returns the results of the query along with loading status.
   - The results are sorted by relevance using the `sortByRelevance` function, which sorts performers based on their names and alias lists.

4. **PerformersFilter Component**:
   - This component utilizes the `ObjectsFilter` component to handle the filtering of performers.
   - It passes the `criterion` and `setCriterion` props to the `ObjectsFilter` component along with the `usePerformerQuery` hook to fetch performers based on the provided query.

### Example Usage:

```jsx
import PerformersFilter from "./PerformersFilter";

// Inside a React component
const initialCriterion = {
  // Initial performers criterion object
  value: { query: "", results: [] },
  modifier: "Equals",
};

const handleSetCriterion = (newCriterion) => {
  console.log("New performers criterion:", newCriterion);
};

<PerformersFilter criterion={initialCriterion} setCriterion={handleSetCriterion} />
```

### Explanation:
This will render a performers filter component that allows users to search for performers based on a query. As the user types in the search field, the component will fetch relevant performers and display them in the results.