## `NumberFilter.tsx`

The `NumberFilter` component is a React functional component responsible for rendering a filter interface for numerical values. It allows users to specify numerical criteria such as equality, inequality, or range.

### Purpose:
The purpose of the `NumberFilter` component is to provide a user interface for specifying numerical filtering criteria. It receives a `NumberCriterion` object representing the filtering criterion and invokes a callback function when the user input changes.

### Props:
1. `criterion`: A `NumberCriterion` object representing the numerical filtering criterion.
2. `onValueChanged`: A callback function invoked when the numerical value changes. It receives the new numerical value as an `INumberValue` object.

### Functionality:
- Determines the type of input based on the `modifier` property of the `criterion` object, such as equality, inequality, or range.
- Renders appropriate form controls (input fields) for the numerical value(s) based on the modifier.
- Handles user input changes by invoking the `onValueChanged` callback function with the updated numerical value(s).

### Example Usage:
```jsx
import { NumberFilter } from "./NumberFilter";

// Inside a React component
<NumberFilter
  criterion={numberCriterion}
  onValueChanged={handleNumberChange}
/>
```
### Explanation:
The NumberFilter component provides a flexible and reusable interface for specifying numerical filtering criteria in various scenarios.