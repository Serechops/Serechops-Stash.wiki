## GalleryEditPanel.tsx

This file contains a React component named `GalleryEditPanel`, which is responsible for rendering a form for editing gallery details including title, code, URLs, date, photographer, rating, scenes, performers, tags, and other information.

- **Dependencies**: 
  - The component imports necessary dependencies such as React, `useEffect`, `useState`, `useIntl` from `react-intl`, and various components, utilities, and hooks from local sources.

- **Props**:
  - `gallery`: An object representing the gallery data.
  - `isVisible`: A boolean indicating whether the panel is visible.
  - `onSubmit`: A function to handle form submission.
  - `onDelete`: A function to handle gallery deletion.

- **State**:
  - Various state variables are used to manage the form values, network state, selected scenes, performers, tags, and studio.

- **Functions**:
  - `onSave`: Asynchronously saves the edited gallery using the provided `onSubmit` function.
  - `onScrapeClicked`: Handles gallery scraping using available scrapers.
  - `onReloadScrapers`: Reloads available scrapers.
  - `onScrapeGalleryURL`: Scrapes gallery details from a given URL.
  - `updateGalleryFromScrapedGallery`: Updates form values based on scraped gallery data.
  - Other utility functions for rendering form fields and handling interactions.

- **Render**:
  - Renders a form for editing gallery details including title, code, URLs, date, photographer, rating, scenes, performers, tags, and other relevant information.
  - Utilizes various form input components such as input fields, dropdowns, date pickers, and selects.
  - Displays buttons for saving and deleting the gallery.
  - Renders a dropdown menu for scraping gallery details using available scrapers.

### Example

```jsx
import React from "react";
import { GalleryEditPanel } from "./GalleryEditPanel";

const MyComponent = () => {
  const galleryData = {...}; // Your gallery data here

  const handleSubmit = async (input) => {
    // Handle form submission
  };

  const handleDelete = () => {
    // Handle gallery deletion
  };

  return (
    <GalleryEditPanel
      gallery={galleryData}
      isVisible={true}
      onSubmit={handleSubmit}
      onDelete={handleDelete}
    />
  );
};

export default MyComponent;
```

### Explanation

This example demonstrates how to use the GalleryEditPanel component within another component (MyComponent). When rendered, it displays a form for editing gallery details. You can integrate this component into your application to provide users with the ability to edit gallery information easily.