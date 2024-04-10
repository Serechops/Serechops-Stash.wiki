## `InputFilter.tsx`

The `InputFilter` component is a React functional component responsible for rendering a simple input filter interface. It allows users to input text or values for filtering based on the provided criterion.

### Purpose:
The purpose of the `InputFilter` component is to provide a basic text input interface for filtering data. It receives a criterion object representing the filtering criteria and invokes a callback function when the input value changes.

### Props:
1. `criterion`: A `Criterion<CriterionValue>` object representing the filtering criterion.
2. `onValueChanged`: A callback function invoked when the value of the input filter changes. It receives the new value as a string parameter.

### Functionality:
- Renders a simple text input field using the `Form.Control` component from `react-bootstrap`.
- Listens for changes in the input field and invokes the `onValueChanged` callback function, passing the new value as a string parameter.
- Displays the current value of the criterion in the input field, if available.

### Example Usage:
```jsx
import { InputFilter } from "./InputFilter";

// Inside a React component
<InputFilter
  criterion={inputCriterion}
  onValueChanged={handleInputChange}
/>
```
### Explanation:
The InputFilter component provides a straightforward interface for users to input text or values for filtering data based on the provided criterion.
