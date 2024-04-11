## `MovieEditPanel.tsx`

This file contains the `MovieEditPanel` component, which is responsible for editing movie details. Below is an overview of its structure and functionality:

### Component Overview

The `MovieEditPanel` component is a complex form component used for editing movie details. Here's a breakdown of its functionality:

- **Props**:
  - `movie`: Partial data of type `GQL.MovieDataFragment` representing the movie to be edited.
  - `onSubmit`: A function to handle the submission of edited movie data.
  - `onCancel`: A function to handle cancellation of the editing process.
  - `onDelete`: A function to handle deletion of the movie.
  - `setFrontImage`: A function to set the front image of the movie.
  - `setBackImage`: A function to set the back image of the movie.
  - `setEncodingImage`: A function to handle image encoding.

- **State**:
  - Manages loading state (`isLoading`), image alert state (`isImageAlertOpen`), and scraped movie data (`scrapedMovie`).
  - Manages the image clipboard state (`imageClipboard`).

- **Form Handling**:
  - Utilizes Formik library for form management and validation.
  - Defines form schema using Yup for validation.
  - Handles form submission and validation errors.

- **Data Fetching and Scraping**:
  - Fetches movie scrapers data (`Scrapers`) and uses it for scraping movie details.
  - Provides functionality to scrape movie details from a URL.
  - Renders a modal dialog for scraping movie details.

- **Image Handling**:
  - Handles front and back image loading and changes.
  - Provides functionality to set images from the clipboard.
  - Renders an image alert modal for image selection.

- **Hotkeys**:
  - Sets up hotkeys for form submission and other actions using Mousetrap library.

- **Prompt Navigation**:
  - Utilizes React Router's `Prompt` component to warn users about unsaved changes before navigation.

- **Rendering**:
  - Renders various form fields for movie details editing.
  - Renders buttons for saving changes, canceling edits, and deleting the movie.
  - Renders navbar for easy navigation and image management.
  - Renders modal dialogs for scraping movie details and selecting images.

- **Effect Hooks**:
  - Manages side effects such as updating state, setting up hotkeys, handling image changes, and managing form values.

- **Utility Functions**:
  - Provides utility functions for rendering form fields (`renderField`), handling image alerts (`renderImageAlert`), and more.

### Explanation:

The `MovieEditPanel` component serves as a comprehensive interface for editing movie details. It handles form submission, validation, image management, scraping movie details, and more. The component offers a user-friendly experience for managing movie data.

### Example Usage:

```jsx
import React from "react";
import { MovieEditPanel } from "./MovieEditPanel";

const EditMoviePage = () => {
  const handleMovieSubmit = async (movieData) => {
    // Logic to submit edited movie data to backend
    console.log("Submitting edited movie data:", movieData);
  };

  const handleCancelEdit = () => {
    // Logic to cancel the editing process
    console.log("Editing cancelled");
  };

  const handleDeleteMovie = () => {
    // Logic to delete the movie
    console.log("Deleting movie");
  };

  const setFrontImage = (imageData) => {
    // Logic to set the front image of the movie
    console.log("Setting front image:", imageData);
  };

  const setBackImage = (imageData) => {
    // Logic to set the back image of the movie
    console.log("Setting back image:", imageData);
  };

  const setEncodingImage = (loading) => {
    // Logic to handle image encoding loading state
    console.log("Image encoding state:", loading ? "Encoding..." : "Done encoding");
  };

  return (
    <div>
      <h1>Edit Movie</h1>
      <MovieEditPanel
        movie={{ /* movie data */ }}
        onSubmit={handleMovieSubmit}
        onCancel={handleCancelEdit}
        onDelete={handleDeleteMovie}
        setFrontImage={setFrontImage}
        setBackImage={setBackImage}
        setEncodingImage={setEncodingImage}
      />
    </div>
  );
};

export default EditMoviePage;
```

### Explanation:
The example usage code demonstrates how to use the MovieEditPanel component within a React application. It defines functions to handle form submission, cancellation, and deletion of a movie, as well as setting front and back images and managing image encoding state. These functions are then passed as props to the MovieEditPanel component along with the movie data to be edited. When the user interacts with the MovieEditPanel, these functions are invoked accordingly to perform the necessary 