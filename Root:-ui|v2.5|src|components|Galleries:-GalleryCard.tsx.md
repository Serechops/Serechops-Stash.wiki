## `GalleryCard.tsx`

The `GalleryCard` component represents a card displaying information about a gallery. It is used to render individual gallery items in a grid layout. The card includes details such as the gallery title, cover image, rating, date, description, and various popover buttons for additional information.

- **Props:**
  - `gallery`: A `SlimGalleryDataFragment` object containing data about the gallery to be displayed.
  - `containerWidth`: The width of the container holding the card.
  - `selecting`: A boolean indicating whether the card is in a selection mode.
  - `selected`: A boolean indicating whether the card is selected.
  - `zoomIndex`: An optional number representing the zoom level of the card.
  - `onSelectedChanged`: A function triggered when the selection status of the card changes.

- **Functionality:**
  - The component dynamically adjusts its width based on the container width and zoom index.
  - It renders various popover buttons for scenes, tags, performers, images, and organized status if applicable.
  - The cover image, rating banner, studio overlay, date, and description are displayed within the card.
  - Users can interact with the card by clicking on it to view more details or selecting it if in selection mode.

- **Dependencies:**
  - The component utilizes Bootstrap components such as `Button`, `ButtonGroup`, `OverlayTrigger`, and `Tooltip` for UI elements.
  - It also uses custom components like `GridCard`, `HoverPopover`, `Icon`, `SceneLink`, `TagLink`, `TruncatedText`, `PerformerPopoverButton`, `PopoverCountButton`, `RatingBanner`, and `StudioOverlay` for specific functionalities.

**Example:**

```jsx
import React from "react";
import GalleryCard from "./GalleryCard";

const MyGallery = () => {
  const galleryData = {
    id: "123",
    title: "My Gallery",
    cover: { paths: { thumbnail: "thumbnail.jpg" } },
    rating100: 80,
    date: "2024-04-09",
    details: "This is a sample gallery.",
    scenes: [{ id: "scene1", title: "Scene 1" }],
    tags: [{ id: "tag1", name: "Tag 1" }],
    performers: [{ id: "performer1", name: "Performer 1" }],
    image_count: 10,
    organized: true,
    studio: { id: "studio1", name: "Studio 1" },
  };

  return <GalleryCard gallery={galleryData} />;
};

export default MyGallery;
```

### Explanation:

In this example, the GalleryCard component is used to render a gallery card with sample data.