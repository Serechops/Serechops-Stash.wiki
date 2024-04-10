## `PhashFilter.tsx`

This file contains a React functional component `PhashFilter` used to filter phash values with a distance criterion. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-bootstrap, and react-intl.

2. **Props**:
   - `criterion`: An object representing the phash distance criterion, including value and distance.
   - `onValueChanged`: A function triggered when the value or distance of the criterion changes.

3. **PhashFilter Component**:
   - This component renders a form group containing two form controls:
     - The first form control is an input field for entering the phash value. It triggers the `valueChanged` function when its value changes.
     - The second form control is an input field for entering the distance. It triggers the `distanceChanged` function when its value changes.
   - The distance input field is only displayed if the criterion's modifier is not `IsNull` or `NotNull`.
   - Both input fields have placeholders set using the `intl.formatMessage` function.

4. **Functions**:
   - `valueChanged`: This function is triggered when the phash value input field's value changes. It updates the criterion's value accordingly.
   - `distanceChanged`: This function is triggered when the distance input field's value changes. It updates the criterion's distance accordingly, ensuring it's a non-negative integer.

### Example Usage:

```jsx
import { PhashFilter } from "./PhashFilter";

// Inside a React component
const initialCriterion = {
  value: { value: "", distance: 0 },
  modifier: "Equals",
};

const handleValueChanged = (newValue) => {
  console.log("New criterion value:", newValue);
};

<PhashFilter criterion={initialCriterion} onValueChanged={handleValueChanged} />
```

### Explanation:
This will render a phash filter component with input fields for entering the phash value and distance. The onValueChanged function will be triggered whenever the user changes the value or distance, logging the updated criterion value to the console.