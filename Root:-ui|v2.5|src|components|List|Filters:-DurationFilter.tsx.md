## `DurationFilter.tsx`

The `DurationFilter` component is a React functional component responsible for rendering UI elements for filtering duration values based on certain criteria. Below is an overview of its purpose, props, and functionality:

### Purpose:
The purpose of the `DurationFilter` component is to provide an interface for users to filter duration values based on various criteria such as equality, range, or comparison to a specific duration.

### Props:
1. `criterion`: A `Criterion` object representing the duration filter criterion, including the modifier (e.g., Equals, GreaterThan, Between) and the current duration value(s).
2. `onValueChanged`: A callback function invoked when the duration filter criterion changes. It receives the updated `INumberValue` object as an argument.

### Functionality:
- Renders input fields for entering duration values based on the criterion modifier.
- Utilizes the `DurationInput` component from `src/components/Shared/DurationInput` to provide a consistent duration input interface.
- Handles changes in duration values and modifiers by invoking the `onValueChanged` callback function with the updated `INumberValue` object.
- Supports various criterion modifiers such as Equals, GreaterThan, LessThan, Between, and NotBetween.

### Example Usage:
```jsx
import { DurationFilter } from "./DurationFilter";

// Inside a React component
<DurationFilter 
  criterion={durationCriterion} 
  onValueChanged={handleDurationFilterChange} 
/>
```

### Explanation:
The DurationFilter component offers users a convenient way to specify duration filter criteria, helping them narrow down datasets based on duration-related conditions.