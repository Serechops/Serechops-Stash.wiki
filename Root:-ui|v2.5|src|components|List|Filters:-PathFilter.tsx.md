## `PathFilter.tsx`

This file contains a React functional component `PathFilter` used to filter paths based on user input or selection from a folder hierarchy. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-bootstrap, and custom components like `FolderSelect`. It also imports `CriterionModifier` from the application's GraphQL-generated types and `ConfigurationContext` from a custom hook.

2. **Props**:
   - `criterion`: An object representing the path criterion to be filtered.
   - `onValueChanged`: A function used to handle changes in the path value.

3. **PathFilter Component**:
   - This component renders either a text input or a folder select component based on the criterion's modifier.
   - If the modifier indicates a regex match (`CriterionModifier.MatchesRegex` or `CriterionModifier.NotMatchesRegex`), it renders a text input.
   - Otherwise, it renders a `FolderSelect` component, allowing users to select a path from a folder hierarchy.
   - The `FolderSelect` component is configured with properties like `currentDirectory`, `onChangeDirectory`, `collapsible`, `quotePath`, `hideError`, and `defaultDirectories`.

### Example Usage:

```jsx
import PathFilter from "./PathFilter";

// Inside a React component
const initialCriterion = {
  // Initial path criterion object
  value: "",
  modifier: "Equals",
};

const handleValueChanged = (newValue) => {
  console.log("New path value:", newValue);
};

<PathFilter criterion={initialCriterion} onValueChanged={handleValueChanged} />
```

### Explanation:
This will render a path filter component that allows users to either input a path directly or select a path from a folder hierarchy. If the filter mode is set to regex, it will render a text input for entering a regex pattern to match paths.