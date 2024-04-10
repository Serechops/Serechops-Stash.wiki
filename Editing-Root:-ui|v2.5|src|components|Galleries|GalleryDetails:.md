## GalleryDetailPanel.tsx

This file contains a React component named `GalleryDetailPanel`, which is responsible for rendering details of a gallery including title, date, rating, tags, performers, and other information.

- **Dependencies**: 
  - The component imports necessary dependencies such as React, `FormattedMessage`, `useIntl` from `react-intl`, and various utilities and components from local sources.

- **Props**:
  - `gallery`: An object representing the gallery data.

- **Functions**:
  - `renderDetails`: Renders gallery details if available.
  - `renderTags`: Renders tags associated with the gallery.
  - `renderPerformers`: Renders performers associated with the gallery.
  
- **Render**:
  - Renders gallery details including title, date, rating, created/updated timestamps, scene code, and photographer information.
  - Renders associated studio logo if available.
  - Utilizes `TruncatedText` and `RatingSystem` components for proper display of long titles and ratings.
  - Dynamically adjusts the width of the gallery details based on the presence of a studio.

### Example

```jsx
import React from "react";
import { GalleryDetailPanel } from "./GalleryDetailPanel";

const MyComponent = () => {
  const galleryData = {...}; // Your gallery data here

  return <GalleryDetailPanel gallery={galleryData} />;
};

export default MyComponent;
```

### Explanation

This example demonstrates how to use the GalleryDetailPanel component within another component (MyComponent). When rendered, it displays the details of a gallery including title, date, rating, tags, performers, and other relevant information. You can integrate this component into your application to provide detailed information about galleries.