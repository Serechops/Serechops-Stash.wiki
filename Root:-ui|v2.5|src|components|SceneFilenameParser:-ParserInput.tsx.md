## `ParserInput.tsx`

This file contains a React component named `ParserInput`, which represents an input form for configuring a parser. It allows users to define parsing patterns, specify ignored words, adjust whitespace characters, and more.

### Components and Hooks Used:
- `React.useState`: Used to manage state within the component.
- `react-bootstrap` components: Utilized for creating form elements and dropdowns.
- `useIntl` from `react-intl`: Used for internationalization.

### Props:

1. `input`: An object containing input configuration data, including pattern, ignored words, whitespace characters, etc.
2. `onFind`: A function to be called when the "Find" button is clicked.
3. `onPageSizeChanged`: A function to handle changes in page size.
4. `showFields`: A map representing fields to be displayed.
5. `setShowFields`: A function to update the displayed fields.

### Functionality:

1. Users can input a parsing pattern, specify ignored words, adjust whitespace characters, and toggle options like capitalizing titles and ignoring organized content.
2. A dropdown menu allows users to select built-in parsing recipes, which automatically populate the input fields with predefined patterns and settings.
3. Users can add parser fields to the pattern by selecting from a dropdown menu of valid fields.
4. The component includes a "Find" button to trigger parsing based on the configured settings.
5. Users can adjust the page size using a dropdown menu.

### Todo:
- There is a commented-out section labeled "TODO - mapping stuff will go here". This section seems reserved for future development or additional functionality related to mapping.

### Example Usage:

```jsx
<ParserInput
  input={inputData}
  onFind={handleFind}
  onPageSizeChanged={handlePageSizeChange}
  showFields={showFields}
  setShowFields={setShowFields}
/>
```

### Explanation:
This component provides a user-friendly interface for configuring parser settings and initiating parsing operations.