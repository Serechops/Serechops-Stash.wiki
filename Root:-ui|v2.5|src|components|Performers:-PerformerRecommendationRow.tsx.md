## `PerformerRecommendationRow.tsx`

This file contains a React functional component `PerformerRecommendationRow` used to display a row of performer recommendations. Here's an overview of its structure and functionalities:

1. **Imports**: The file imports necessary modules and components from React, React Router, Ant Design, and custom utilities.

2. **Component Props**:
   - `isTouch`: A boolean indicating whether the device is touch-enabled.
   - `filter`: An object representing the filter criteria for performer recommendations.
   - `header`: The header text for the recommendation row.

3. **Component Logic**:
   - Uses the `useFindPerformers` hook to fetch performer data based on the provided filter criteria.
   - Determines the total count of performers (`cardCount`) from the query result.

4. **Conditional Rendering**:
   - If the performer data is not loading and `cardCount` is not available, the component returns `null`, indicating no recommendations to display.
   - Otherwise, it renders a `RecommendationRow` component with the provided header and a link to view all performers matching the filter criteria.
   
5. **Slider Component**:
   - Utilizes the `Slider` component from Ant Design to create a carousel for displaying performer cards.
   - Configures the slider settings based on the total count of performers or the items per page from the filter, and whether the device is touch-enabled.

6. **Rendering Performer Cards**:
   - While loading performer data, it renders placeholder skeleton cards.
   - Once the data is available, it maps over the performers and renders `PerformerCard` components for each performer.

### Example Usage:

```jsx
<PerformerRecommendationRow isTouch={isTouchDevice} filter={filterCriteria} header="Recommended Performers" />
```

### Explanation:
This will render a row of performer recommendations with a carousel of performer cards and a link to view all performers matching the filter criteria.