## `PerformerCard.tsx`

This file contains a React functional component `PerformerCard` used to display performer information in a card format. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-router-dom, react-intl, and other custom utilities and components.

2. **Props**:
   - `performer`: A `GQL.PerformerDataFragment` representing the performer whose information is displayed.
   - `containerWidth`: An optional parameter representing the width of the container.
   - `ageFromDate`: An optional parameter representing the reference date for calculating the performer's age.
   - `selecting`: An optional boolean parameter indicating whether the performer is being selected.
   - `selected`: An optional boolean parameter indicating whether the performer is selected.
   - `onSelectedChanged`: An optional function triggered when the selection status changes.
   - `extraCriteria`: An optional parameter containing extra criteria for filtering performer information.

3. **Rendering**:
   - The component renders a `GridCard` with performer information.
   - It displays the performer's name, disambiguation, image, age, and country flag.
   - Various popover buttons are rendered for scenes, images, galleries, tags, movies, and other criteria.
   - A favorite icon and rating banner are displayed if available.
   - The card's width is dynamically adjusted based on the container width and screen size.

4. **Functions**:
   - `onToggleFavorite`: Handles toggling the performer's favorite status.
   - `maybeRenderScenesPopoverButton`, `maybeRenderImagesPopoverButton`, `maybeRenderGalleriesPopoverButton`, `maybeRenderTagPopoverButton`, `maybeRenderOCounter`, `maybeRenderMoviesPopoverButton`: Helper functions to conditionally render popover buttons.
   - `maybeRenderPopoverButtonGroup`: Renders a button group containing popover buttons.
   - `maybeRenderRatingBanner`, `maybeRenderFlag`: Helper functions to conditionally render the rating banner and country flag.

### Example Usage:

```jsx
import PerformerCard from "./PerformerCard";
import { GQL } from "src/core/generated-graphql";

// Inside a React component
<PerformerCard performer={performerData} />;
```

### Explanation:
This will render a card displaying information about the performer specified in the performerData variable.