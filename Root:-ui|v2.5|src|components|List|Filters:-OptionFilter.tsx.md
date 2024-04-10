## `OptionFilter.tsx`

This file contains two React functional components: `OptionFilter` and `OptionListFilter`. These components are used to filter options based on user selection using radio buttons or checkboxes. Here's an explanation of their structures and functionalities:

1. **Imports**: The file imports necessary modules and components from React, react-bootstrap, and `cloneDeep` from lodash-es.

2. **Props**:
   - `criterion`: An object representing the criterion for filtering options.
   - `setCriterion`: A function used to set the updated criterion after user selection.

3. **OptionFilter Component**:
   - This component renders radio buttons for each option in the `options` array of the criterion.
   - Each radio button corresponds to a single option, and the user can select only one option at a time.
   - The component tracks the selected option using the `criterion.value` property.
   - When an option is selected, the `onSelect` function updates the criterion's value accordingly.

4. **OptionListFilter Component**:
   - This component renders checkboxes for each option in the `options` array of the criterion.
   - Each checkbox corresponds to a single option, and the user can select multiple options.
   - The component tracks the selected options using the `criterion.value` property, which is expected to be an array of strings.
   - When an option is selected or deselected, the `onSelect` function updates the criterion's value accordingly.

### Example Usage:

```jsx
import { OptionFilter, OptionListFilter } from "./OptionFilter";

// Inside a React component
const initialCriterion = {
  // Initial criterion object
  value: "",
  modifier: "Equals",
  criterionOption: {
    options: ["Option 1", "Option 2", "Option 3"],
  },
};

const handleCriterionChange = (updatedCriterion) => {
  console.log("Updated criterion:", updatedCriterion);
};

<OptionFilter criterion={initialCriterion} setCriterion={handleCriterionChange} />
<OptionListFilter criterion={initialCriterion} setCriterion={handleCriterionChange} />
```

### Explanation:
This will render two option filters: one with radio buttons (OptionFilter) and the other with checkboxes (OptionListFilter). Users can select options based on their preferences, and the selected options will be reflected in the updated criterion object passed to the setCriterion function.