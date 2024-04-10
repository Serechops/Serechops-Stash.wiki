## `PerformerCardGrid.tsx`

This file contains a React functional component `PerformerCardGrid` used to display a grid of performer cards. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React and custom utilities and components.

2. **Props**:
   - `performers`: An array of `GQL.PerformerDataFragment` representing the performers to be displayed.
   - `selectedIds`: A set containing the IDs of selected performers.
   - `zoomIndex`: An index representing the zoom level of the grid (not utilized in this component).
   - `onSelectChange`: A function triggered when the selection status of a performer changes.
   - `extraCriteria`: An optional parameter containing extra criteria for filtering performer information.

3. **Rendering**:
   - The component renders a `<div>` with the class `row justify-content-center` to align the grid horizontally centered.
   - It maps over the `performers` array and renders a `PerformerCard` component for each performer.
   - Each `PerformerCard` component is provided with necessary props such as `containerWidth`, `selecting`, `selected`, and event handlers.

4. **Hooks**:
   - It utilizes the `useContainerDimensions` hook to dynamically determine the width of the container for each card.

### Example Usage:

```jsx
import PerformerCardGrid from "./PerformerCardGrid";
import { GQL } from "src/core/generated-graphql";

// Inside a React component
<PerformerCardGrid performers={performersData} selectedIds={selectedIds} onSelectChange={handleSelectChange} />;
```

### Explanation:
This will render a grid of performer cards based on the provided performersData array with the specified selection status.