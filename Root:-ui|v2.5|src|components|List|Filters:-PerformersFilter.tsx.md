## `PerformersFilter.tsx`

The `PerformersFilter` component is a React functional component responsible for filtering performers based on certain criteria.

### Purpose:
The purpose of the `PerformersFilter` component is to provide a user interface for selecting performers based on filtering criteria such as performer name or alias. It utilizes the `ObjectsFilter` component to render the filtering interface.

### Props:
1. `criterion`: A `PerformersCriterion` object representing the filtering criterion for performers.
2. `setCriterion`: A function used to set the performers criterion with updated values.

### Functionality:
- Utilizes the `useFindPerformersQuery` hook from Apollo Client to fetch performers data based on the provided filtering query.
- Implements a custom hook `usePerformerQuery` to handle performer query and sorting logic.
- Renders the filtering interface using the `ObjectsFilter` component, passing the performer filtering criterion and the custom hook for fetching performer data.
- Allows users to search for performers and select them based on the filtering criteria.
- Enhances the filtering capabilities of the application by enabling users to filter and select performers efficiently.

The `PerformersFilter` component plays a crucial role in enabling users to filter and select performers, facilitating better organization and management of performer-related data within the application.
