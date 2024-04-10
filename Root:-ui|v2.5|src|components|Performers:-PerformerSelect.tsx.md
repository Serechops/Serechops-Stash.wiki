## `PerformerSelect.tsx`

This file contains two React functional components, `PerformerSelect` and `PerformerIDSelect`, which are used for selecting performers. Here's a breakdown of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-select, classNames, and other custom modules related to GraphQL queries and internationalization.

2. **Types**:
   - `SelectObject`: Defines an object with `id`, `name`, and `title` properties.
   - `Performer`: Represents the structure of a performer object retrieved from GraphQL.
   - `Option`: Represents an option for the performer select component.

3. **PerformerSelect Component**:
   - This component handles the selection of performers.
   - It loads performers based on the input string using GraphQL queries.
   - Provides options for creating new performers.
   - Renders performer options with additional information like images and aliases.

4. **PerformerIDSelect Component**:
   - This component is similar to `PerformerSelect` but is specifically designed to handle performer IDs.
   - It loads performer objects by their IDs using GraphQL queries.
   - Manages the state of selected performers.

5. **Functions**:
   - `loadPerformers`: Asynchronously loads performers based on the input string using GraphQL queries.
   - `onCreate`: Handles the creation of a new performer.
   - `isValidNewOption`: Checks if the input value is a valid new performer option.

### Example Modification:

Suppose we want to add an additional feature to the `PerformerSelect` component to display a custom message when no performers are found based on the search input.

```jsx
// Inside the loadPerformers function
async function loadPerformers(input: string): Promise<Option[]> {
  // Existing code...
  const options = sortByRelevance(
    input,
    query.data.findPerformers.performers,
    (p) => p.name,
    (p) => p.alias_list
  ).map((performer) => ({
    value: performer.id,
    object: performer,
  }));
  
  // Display a message when no performers are found
  if (options.length === 0) {
    return [{ value: "", label: "No performers found" }];
  }
  
  return options;
}
```

### Explanation:
With this modification, if no performers are found based on the search input, the component will display a message "No performers found" instead of rendering an empty list. This enhances the user experience by providing feedback when no search results are available.