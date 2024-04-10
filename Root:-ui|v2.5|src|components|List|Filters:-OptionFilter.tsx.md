## `OptionFilter.tsx`

The `OptionFilter` component is a React functional component responsible for rendering a filter interface for selecting a single option from a list of options.

### Purpose:
The purpose of the `OptionFilter` component is to provide a user interface for selecting a single option from a list of options. It receives a `Criterion` object representing the filtering criterion and allows users to select one option from the available options.

### Props:
1. `criterion`: A `Criterion<CriterionValue>` object representing the filtering criterion.
2. `setCriterion`: A callback function to set the updated criterion after a selection is made.

### Functionality:
- Renders a list of radio buttons, each representing an option from the available options.
- Handles selection changes by updating the criterion object and invoking the `setCriterion` callback with the updated criterion.

## `OptionListFilter.tsx`

The `OptionListFilter` component is a React functional component responsible for rendering a filter interface for selecting multiple options from a list of options.

### Purpose:
The purpose of the `OptionListFilter` component is to provide a user interface for selecting multiple options from a list of options. It receives a `Criterion` object representing the filtering criterion and allows users to select multiple options from the available options.

### Props:
1. `criterion`: A `Criterion<CriterionValue>` object representing the filtering criterion.
2. `setCriterion`: A callback function to set the updated criterion after selections are made.

### Functionality:
- Renders a list of checkboxes, each representing an option from the available options.
- Handles selection changes by updating the criterion object and invoking the `setCriterion` callback with the updated criterion.

These components offer flexible and reusable interfaces for selecting single or multiple options from a list of options in various filtering scenarios.