## `GalleryViewer.tsx`

The `GalleryViewer` component is responsible for displaying a gallery of images. It retrieves images associated with a specific gallery ID and renders them using the `react-photo-gallery` component. Additionally, it supports a lightbox feature for viewing images in a larger format.

- **Props:**
  - `galleryId: string`: The ID of the gallery for which images are to be displayed.

- **Component Structure:**
  - The component queries image data using the `useFindImagesQuery` hook from GraphQL.
  - It extracts the necessary image information such as URL, dimensions, and title.
  - Images are rendered using the `Gallery` component from `react-photo-gallery`, which arranges images in a grid layout.
  - Clicking on an image triggers the `showLightboxOnClick` function to open the lightbox for viewing images in a larger format.

- **Functionality:**
  - The component supports lazy loading of images, enhancing performance by only loading images when needed.
  - It utilizes a lightbox feature, enabling users to view images in a modal overlay with navigation controls.

**Example:**

```jsx
import React from "react";
import { GalleryViewer } from "./GalleryViewer";

const MyGalleryComponent = () => {
  const galleryId = "123"; // Replace with actual gallery ID

  return <GalleryViewer galleryId={galleryId} />;
};

export default MyGalleryComponent;
```

### Explanation:

In this example, the GalleryViewer component is used to display images from a gallery identified by the ID "123".
