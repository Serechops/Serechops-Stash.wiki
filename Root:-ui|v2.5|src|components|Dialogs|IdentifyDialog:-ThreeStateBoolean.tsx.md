# ThreeStateBoolean.tsx

This file contains a component for a three-state boolean input.

## `ThreeStateBoolean` Component:

### Props:
- `id`: Unique identifier for the input element.
- `value`: Current value of the boolean.
- `setValue`: Function to set the value of the boolean.
- `allowUndefined`: Boolean flag indicating whether undefined state is allowed (default: true).
- `label`: Optional label for the input.
- `disabled`: Boolean flag indicating whether the input is disabled.
- `defaultValue`: Default value for the boolean.
- `tooltip`: Optional tooltip text for the input.

### Description:
- This component provides a three-state boolean input, allowing users to toggle between true, false, and undefined states.
- It supports custom labels, disabled state, default value, and tooltips.
- If `allowUndefined` is set to false, the component behaves as a standard checkbox input.
- The component displays radio buttons for selecting true, false, or undefined states when `allowUndefined` is true.

#### Example of Modification:
```jsx
<ThreeStateBoolean
  id="exampleThreeStateBoolean"
  value={value}
  setValue={setValue}
  allowUndefined={true}
  label="Enable feature"
  disabled={false}
  defaultValue={false}
  tooltip="Toggle to enable or disable the feature"
/>
```

### Explanation:

In this example, value represents the current value of the boolean, setValue function is used to update the value, label is set to "Enable feature", defaultValue is set to false, and tooltip provides additional information about the input.