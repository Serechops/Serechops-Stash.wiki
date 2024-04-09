## `Galleries.tsx`

The `Galleries` component is responsible for rendering the main page for galleries. It primarily consists of a list of galleries (`GalleryList`), which is displayed using the `GalleryList` component. Additionally, it utilizes the `useScrollToTopOnMount` hook to ensure that the page scrolls to the top when mounted.

- **Functionality:**
  - The `Galleries` component renders the `GalleryList` component, which displays a list of galleries.
  - It sets the `persistState` prop of the `GalleryList` component to `PersistanceLevel.ALL`, indicating that the state of the gallery list should persist across page refreshes.
  - The `useScrollToTopOnMount` hook is used to scroll the page to the top when the component is mounted.

The `GalleryRoutes` component defines the routes related to galleries using the React Router `Switch` component.

- **Functionality:**
  - It sets up routing for different gallery-related pages, such as the main galleries page (`/galleries`), the gallery creation page (`/galleries/new`), and individual gallery detail pages (`/galleries/:id/:tab`).
  - The `Gallery` component is rendered for individual gallery detail pages, and the `GalleryCreate` component is rendered for the gallery creation page.
  - It uses the `Helmet` component from `react-helmet` to dynamically update the page title based on the current route.

**Example:**

```jsx
import React from "react";
import { BrowserRouter as Router } from "react-router-dom";
import GalleryRoutes from "./GalleryRoutes";

const App = () => {
  return (
    <Router>
      <GalleryRoutes />
    </Router>
  );
};

export default App;
```

### Explanation:

In this example, the GalleryRoutes component is wrapped in a Router component to enable routing functionality for the galleries within the React application.