## `performerAppearsWithPanel.tsx`

This file contains a React functional component responsible for rendering a panel that displays performers who appear with the given performer.

### `PerformerAppearsWithPanel` Component:
- This component receives props including `active` (indicating whether the panel is active) and `performer` (information about the performer).
- It constructs a performer value object based on the provided performer data.
- Utilizes a filter hook (`usePerformerFilterHook`) to filter performers based on the provided performer's data.
- Renders a `PerformerList` component, passing the filter hook, extra criteria, and whether to alter the query based on the `active` prop.

### Props:
- `active`: Indicates whether the panel is active.
- `performer`: Information about the performer whose appearing performers are displayed.

### Functionality:
- Constructs performer value and extra criteria objects.
- Utilizes a filter hook to filter performers based on the provided performer's data.
- Renders a list of performers who appear with the given performer.

### Example Usage:
```jsx
<PerformerAppearsWithPanel active={true} performer={performerData} />
```

### Explanation:
In this example, the PerformerAppearsWithPanel component is used to render a panel displaying performers who appear with the specified performer. The active prop is set to true, indicating that the panel is active, and performerData contains information about the performer.