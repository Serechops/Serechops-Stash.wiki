## `SceneDuplicateChecker.tsx`

This file defines a React functional component called `SceneDuplicateChecker`, which is responsible for checking and managing duplicate scenes.

### Component Functionality:

1. **Imports**:
   - The component imports necessary modules and components from React, React Bootstrap, and other custom utilities.

2. **Component State**:
   - It manages various states using React hooks, such as `useState`.

3. **GraphQL Queries**:
   - It uses GraphQL queries to fetch data about duplicate scenes and missing phashes.

4. **Render Methods**:
   - It renders components to display information about duplicate scenes, including scene titles, details, duration, filesize, resolution, bitrate, codec, and actions (e.g., delete, merge).

5. **Pagination**:
   - It renders pagination controls to navigate through multiple pages of duplicate scenes.

6. **Filtering and Selection**:
   - It allows users to filter scenes based on search accuracy, duration difference, and select options like selecting scenes with the largest resolution, largest file, oldest, or youngest scenes.

7. **Actions**:
   - It provides actions such as deleting selected scenes, editing scenes, and merging scenes.

8. **Error Handling**:
   - It handles errors and displays error messages if there is an issue with fetching data.

### Example Usage:

```jsx
<SceneDuplicateChecker />
```

### Explanation:
This component can be used in any parent component where duplicate scene checking functionality is required.