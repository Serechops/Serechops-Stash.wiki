## `CriterionEditor.tsx`

The `CriterionEditor.tsx` file contains React functional components responsible for rendering and editing different types of filter criteria used in the application. It allows users to modify filter criteria based on various data types and modifiers.

1. **GenericCriterionEditor Component**:
   - Renders the editor for generic criteria, such as number, date, timestamp, labeled ID, hierarchical labeled ID, option, path, duration, rating, phash, and input.
   - Dynamically selects the appropriate filter component based on the type of criterion and its value.
   - Handles criterion modifiers and value changes.

2. **CriterionEditor Component**:
   - Determines whether to render the generic criterion editor or a specialized filter based on the type of criterion.
   - Specialized filters include boolean filter and specific filter components for performers, studios, tags, and country.

3. **Filter Components**:
   - Each filter component corresponds to a specific type of criterion, providing UI elements for modifying criterion values.
   - Examples include `NumberFilter`, `DateFilter`, `TimestampFilter`, `DurationFilter`, `RatingFilter`, `PhashFilter`, `InputFilter`, `OptionFilter`, `PathFilter`, `StashIDFilter`, `PerformersFilter`, `StudiosFilter`, `TagsFilter`, `HierarchicalLabelValueFilter`, `LabeledIdFilter`, `BooleanFilter`, and `CountrySelect`.

4. **Modifier Selector**:
   - Allows users to select criterion modifiers when applicable, controlling how the filter criteria are applied.
   - Displays buttons for available modifiers and updates the criterion with the selected modifier.

### Example Modification:

Let's say you want to add a new type of criterion called `CustomCriterion`. You can modify the `CriterionEditor.tsx` file to include support for this criterion by creating a new filter component `CustomFilter` and updating the `GenericCriterionEditor` component to handle `CustomCriterion`.

```typescript
import { CustomCriterion } from "src/models/list-filter/criteria/custom";
import { CustomFilter } from "./Filters/CustomFilter";

// Inside the GenericCriterionEditor component
if (criterion instanceof CustomCriterion) {
  return <CustomFilter criterion={criterion} onValueChanged={onValueChanged} />;
}
```

### Explanation:

This modification adds support for the CustomCriterion type, allowing users to edit filter criteria of this type using the CustomFilter component.