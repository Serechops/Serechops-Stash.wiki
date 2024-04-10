## `Image.tsx`

The `Image.tsx` file contains React components responsible for displaying detailed information about an image, including its metadata, file information, editing options, and visual representation.

1. **ImagePage Component**:
   - Renders the main content of the image page.
   - Utilizes various hooks and functions from `StashService` to perform actions such as incrementing/decrementing O-counter, resetting O-counter, updating image metadata, and rescanning metadata.
   - Allows users to navigate between different tabs to view image details, file information, and edit options.
   - Provides buttons for performing operations such as rescanning metadata and deleting the image.

2. **ImageLoader Component**:
   - Acts as a wrapper component to load image data based on the image ID from the URL parameters.
   - Utilizes the `useFindImage` hook from `StashService` to fetch image data.
   - Renders a loading indicator while the image data is being fetched.
   - Displays an error message if there's an error fetching the image data or if no image is found with the provided ID.
   - Renders the `ImagePage` component with the fetched image data once it's available.

### Example Modification:

Let's say you want to add a button to toggle the visibility of the image details panel. Here's how you can modify the `ImagePage` component to include a toggle button:

```typescript
import React, { useState } from "react";

const ImagePage: React.FC<IProps> = ({ image }) => {
  const [showDetails, setShowDetails] = useState(true);

  const toggleDetails = () => {
    setShowDetails(!showDetails);
  };

  return (
    <div>
      <button onClick={toggleDetails}>
        {showDetails ? "Hide Details" : "Show Details"}
      </button>
      {showDetails && (
        <div>
          {/* Render image details here */}
        </div>
      )}
    </div>
  );
};
```

### Explanation:

This modification adds a button to toggle the visibility of the image details panel. Clicking the button toggles between showing and hiding the details panel.