## `BooleanFilter.tsx`

This file contains a React functional component named `BooleanFilter`. Below is an overview of its purpose, props, and functionality:

### Purpose:
The `BooleanFilter` component is used to render UI elements for filtering boolean values (true/false). It provides radio buttons for selecting either true or false, and it reacts to user selections by invoking a callback function provided via props to update the filter criterion.

### Props:
1. `criterion`: A `BooleanCriterion` object representing the boolean filter criterion, including the current value.
2. `setCriterion`: A callback function invoked when the filter criterion changes. It receives the updated `BooleanCriterion` object as an argument.

### Functionality:
- Renders two radio buttons for selecting true or false.
- Handles user selections and updates the boolean criterion accordingly.
- Utilizes lodash's `cloneDeep` function to create a deep copy of the criterion object before modifying it.
- Reacts to changes in the selected value by invoking the `setCriterion` callback function with the updated criterion object.

### Example Usage:
```jsx
import { BooleanFilter } from "./BooleanFilter";

// Inside a React component
<BooleanFilter 
  criterion={booleanCriterion} 
  setCriterion={setBooleanCriterion} 
/>
```

### Explanation:
This component provides a simple interface for filtering boolean values (true/false) and allows users to toggle between the two options to apply the filter criteria.