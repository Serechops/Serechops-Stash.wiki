## `GalleryWallCard.tsx`

This React component, `GalleryWallCard`, represents a card for displaying gallery information in a wall-like layout. It includes details such as the gallery's cover image, title, performers, rating, and date.

- **Props:**
  - `gallery: GQL.SlimGalleryDataFragment`: The gallery data object containing information about the gallery to be displayed in the card.

- **Component Structure:**
  - The component renders a `section` element with the class name `GalleryWallCard`, along with an orientation class based on the aspect ratio of the gallery's cover image (`landscape` or `portrait`).
  - Inside the `section`, it displays the gallery's rating using the `RatingSystem` component.
  - The gallery's cover image is rendered as an `img` element with the class name `GalleryWallCard-img`.
  - The card's footer contains details such as the gallery's title, performers, and date, wrapped inside a `Link` component to navigate to the gallery's details page.
  - The title and performers are truncated using the `TruncatedText` component if they exceed a certain length.

- **Event Handling:**
  - Clicking or pressing the card triggers the `showLightboxStart` function, which initiates the lightbox view for the gallery.
  - Clicking the link to the gallery details page stops event propagation to prevent triggering the card's click event.

**Example:**

```jsx
import React from "react";
import { GalleryWallCard } from "./GalleryWallCard";

const MyComponent = () => {
  const galleryData = {
    id: "123",
    cover: {
      paths: {
        thumbnail: "/path/to/thumbnail.jpg"
      },
      files: [{ width: 200, height: 300 }]
    },
    rating100: 85,
    performers: [{ name: "Performer 1" }, { name: "Performer 2" }],
    date: "2024-04-12",
    // Other gallery data...
  };

  return <GalleryWallCard gallery={galleryData} />;
};

export default MyComponent;
```

### Explanation:

In this example, the GalleryWallCard component is used to display a card for a gallery with specific data such as the cover image, rating, performers, and date.