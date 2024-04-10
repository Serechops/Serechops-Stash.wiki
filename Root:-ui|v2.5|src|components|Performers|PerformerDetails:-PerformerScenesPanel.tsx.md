## `PerformerScenesPanel.tsx`

This file contains a React functional component called `PerformerScenesPanel`, which is responsible for displaying a panel of scenes associated with a specific performer.

### Component Overview:
- This component receives props:
  - `active`: A boolean indicating whether the panel is active or not.
  - `performer`: A GraphQL fragment containing data about the performer.
- It utilizes the `usePerformerFilterHook` from the `src/core/performers` module to generate a filter hook specific to the performer.
- The `filterHook` generated is then passed to the `SceneList` component as a prop, along with the `alterQuery` prop set based on the `active` boolean.

### Example Usage:
```jsx
<PerformerScenesPanel active={true} performer={performerData} />
```

### Explanation:
In this example, the PerformerScenesPanel component is rendered with the active prop set to true, indicating that the panel is active, and the performer prop containing data about the performer.

This component can be included within a larger UI component or layout to display scenes associated with a performer, typically within a tabbed interface or a performer details page.