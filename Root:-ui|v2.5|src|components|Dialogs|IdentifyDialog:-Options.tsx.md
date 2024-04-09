## `OptionsEditor.tsx`

This file contains a component responsible for editing options for identifying metadata.

## `OptionsEditor` Component:

### Props:
- `options`: The current options for identifying metadata.
- `setOptions`: Function to update the options.
- `source`: The source of the metadata.
- `defaultOptions`: Default options for identifying metadata.
- `setEditingField`: Function to toggle editing of fields.

### Description:
- This component renders form fields to edit various options for identifying metadata.
- It allows users to modify options such as including male performers, setting cover images, organizing metadata, skipping multiple matches, and skipping single-name performers.
- Users can also set default options and toggle editing of specific fields.

#### Example of Modification:
```jsx
<OptionsEditor
  options={currentOptions}
  setOptions={setOptions}
  source={selectedSource}
  defaultOptions={defaultOptions}
  setEditingField={setEditingField}
/>
```
### Explanation: 

In this example, currentOptions represents the current options for identifying metadata, selectedSource represents the selected source of the metadata, and defaultOptions represents the default options. The setOptions function is used to update the options, and setEditingField function is used to toggle editing of fields.
