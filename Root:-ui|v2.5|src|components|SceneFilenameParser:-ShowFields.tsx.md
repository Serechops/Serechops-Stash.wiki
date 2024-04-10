## `ShowFields.tsx`

This file defines a React functional component called `ShowFields`, which is responsible for managing and displaying a list of fields with toggle buttons to enable or disable them.

### Component Functionality:

1. **Imports**:
   - The component imports necessary modules and components from React, React Bootstrap, and FontAwesome for icons.

2. **Props**:
   - `fields`: A map of field labels to boolean values indicating whether each field is enabled or disabled.
   - `onShowFieldsChanged`: A callback function triggered when the state of the fields is changed.

3. **Component State**:
   - It manages the state of whether the list of fields is open or closed using the `useState` hook.

4. **Event Handling**:
   - It handles clicks on toggle buttons to enable or disable fields. When a button is clicked, the corresponding field's state is toggled, and the `onShowFieldsChanged` callback is invoked with the updated fields map.

5. **Rendering**:
   - It renders a button to toggle the visibility of the list of fields. When clicked, it displays a collapse component containing the list of fields as toggle buttons.

6. **Icons**:
   - It uses FontAwesome icons to indicate the state of each field (checked or unchecked) and to show the toggle state of the field list.

### Example Usage:

```jsx
<ShowFields
  fields={fieldsMap}
  onShowFieldsChanged={handleShowFieldsChanged}
/>
```

### Explanation:
This component can be used in any parent component where users need to toggle the visibility of fields.