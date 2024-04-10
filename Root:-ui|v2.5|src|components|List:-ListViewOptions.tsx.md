## `ListViewOptions.tsx`

This file contains the `ListViewOptions` component, which provides options for changing the display mode and zoom level in a list view. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-bootstrap, etc.

2. **Interfaces**:
   - `IListViewOptionsProps`: Defines the props for the `ListViewOptions` component.

3. **ListViewOptions Component**:
   - This component renders options for changing the display mode and zoom level in a list view.
   - It receives props such as `zoomIndex`, `onSetZoom`, `displayMode`, `onSetDisplayMode`, and `displayModeOptions`.
   - The component listens for keyboard shortcuts using `Mousetrap` library to change display modes and zoom levels.
   - It renders buttons for each available display mode (`Grid`, `List`, `Wall`, etc.) and handles their click events to change the display mode.
   - The component also renders a zoom slider if the display mode is set to `Grid`, allowing users to adjust the zoom level.
   - The `maybeRenderDisplayModeOptions` function renders buttons for each available display mode.
   - The `maybeRenderZoom` function renders the zoom slider if applicable.

4. **Example Usage**:

```jsx
import { ListViewOptions } from "./ListViewOptions";

// Inside a React component
<ListViewOptions 
  zoomIndex={zoomIndex} 
  onSetZoom={handleZoomChange} 
  displayMode={displayMode} 
  onSetDisplayMode={setDisplayMode} 
  displayModeOptions={displayModeOptions} 
/>
```

### Explanation:
This will render options for changing the display mode and zoom level in a list view. Users can switch between different display modes and adjust the zoom level if applicable.