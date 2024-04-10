## `FilterTags.tsx`

The `FilterTags.tsx` file contains a React functional component responsible for rendering filter tags. These tags represent the selected filter criteria in the filter dialog, allowing users to view, edit, and remove individual criteria.

1. **FilterTags Component**:
   - Receives an array of filter criteria as props.
   - Renders each filter criterion as a badge tag.
   - Provides functionality to edit or remove individual criteria.
   - Includes a button to remove all filter criteria at once if there are more than two criteria selected.

2. **Functionalities**:
   - Renders each filter criterion as a badge tag with the criterion label.
   - Allows users to click on a filter tag to edit the corresponding criterion.
   - Provides a button within each tag to remove the associated criterion.
   - If there are more than two filter criteria selected, displays a button to clear all filter criteria at once.

### Example Modification:

Suppose you want to add a tooltip to each filter tag to provide additional information about the criterion. You can modify the `FilterTags.tsx` file to include tooltips for each tag.

```typescript
// Inside the renderFilterTags function

import OverlayTrigger from "react-bootstrap/OverlayTrigger";
import Tooltip from "react-bootstrap/Tooltip";

function renderFilterTags() {
  return criteria.map((criterion) => (
    <OverlayTrigger
      key={criterion.getId()}
      placement="top"
      overlay={<Tooltip>{criterion.getDescription()}</Tooltip>}
    >
      <Badge
        className="tag-item"
        variant="secondary"
        onClick={() => onClickCriterionTag(criterion)}
      >
        {criterion.getLabel(intl)}
        <Button
          variant="secondary"
          onClick={($event) => onRemoveCriterionTag(criterion, $event)}
        >
          <Icon icon={faTimes} />
        </Button>
      </Badge>
    </OverlayTrigger>
  ));
}
```

### Explanation:

This modification adds tooltips to each filter tag that display the criterion description when hovered over by the user.