## `TimestampFilter.tsx`

This file contains a React functional component named `TimestampFilter`. Below is an overview of its purpose, props, and functionality:

### Purpose:
The `TimestampFilter` component is used to render UI elements for filtering timestamp values based on different criteria modifiers, such as Equals, NotEquals, GreaterThan, LessThan, Between, and NotBetween. It provides input fields for specifying timestamp values and reacts to changes in these values by invoking a callback function provided via props.

### Props:
1. `criterion`: A `Criterion` object containing information about the filter criterion, including the current value, modifier, etc.
2. `onValueChanged`: A callback function invoked when the value of the filter criterion changes. It receives the updated timestamp value as an argument.

### Functionality:
- Determines which input controls to render based on the criterion's modifier.
- Renders input fields for specifying the timestamp value(s) based on the criterion modifier.
- Provides placeholders and formatting for the input fields.
- Handles changes in the input fields and updates the timestamp value accordingly.
- Supports input of both date and time components.

### Example Usage:
```jsx
import { TimestampFilter } from "./TimestampFilter";

// Inside a React component
<TimestampFilter 
  criterion={timestampCriterion} 
  onValueChanged={handleTimestampValueChange} 
/>
```

### Explanation:
This component allows users to filter timestamp values based on various criteria modifiers and provides a user-friendly interface for specifying these values.