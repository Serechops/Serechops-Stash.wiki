## `DateFilter.tsx`

The `DateFilter` component is a React functional component responsible for rendering UI elements for filtering date values based on certain criteria. Below is an overview of its purpose, props, and functionality:

### Purpose:
The purpose of the `DateFilter` component is to provide an interface for users to filter date values based on various criteria such as equality, range, or comparison to a specific date.

### Props:
1. `criterion`: A `Criterion` object representing the date filter criterion, including the modifier (e.g., Equals, GreaterThan, Between) and the current date value(s).
2. `onValueChanged`: A callback function invoked when the date filter criterion changes. It receives the updated `IDateValue` object as an argument.

### Functionality:
- Renders input fields for entering date values based on the criterion modifier.
- Utilizes the `DateInput` component from `src/components/Shared/DateInput` to provide a consistent date input interface.
- Handles changes in date values and modifiers by invoking the `onValueChanged` callback function with the updated `IDateValue` object.
- Supports various criterion modifiers such as Equals, GreaterThan, LessThan, Between, and NotBetween.

### Example Usage:
```jsx
import { DateFilter } from "./DateFilter";

// Inside a React component
<DateFilter 
  criterion={dateCriterion} 
  onValueChanged={handleDateFilterChange} 
/>
```

### Explanation:
The DateFilter component offers users a convenient way to specify date filter criteria, helping them narrow down datasets based on date-related conditions.