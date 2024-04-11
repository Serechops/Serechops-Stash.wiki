## `Movie.tsx`

This file contains the `MoviePage` component and `MovieLoader` component.

### `MoviePage` Component

The `MoviePage` component is a React functional component responsible for displaying details and functionalities related to a movie. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from various libraries and files, including React, React Bootstrap, React Intl, and others.

2. **Props**:
   - `movie`: An object of type `GQL.MovieDataFragment` representing the movie data to be displayed and manipulated.

3. **State**:
   - `collapsed`: A boolean state indicating whether the details section is collapsed or expanded.
   - `isEditing`: A boolean state indicating whether the component is in editing mode.
   - `isDeleteAlertOpen`: A boolean state indicating whether the delete alert modal is open.
   - `frontImage`: A state to manage the front image of the movie.
   - `backImage`: A state to manage the back image of the movie.
   - `encodingImage`: A state indicating whether an image is being encoded.

4. **Hooks**: The component utilizes various React hooks such as `useState`, `useEffect`, and custom hooks like `useToast`, `useRatingKeybinds`, `useLoadStickyHeader`, and `useScrollToTopOnMount` for managing state, performing side effects, and handling specific functionalities.

5. **Functions**:
   - `onSave`: An async function triggered when saving movie details after editing.
   - `onDelete`: An async function triggered when deleting a movie.
   - `toggleEditing`: A function to toggle the editing mode of the component.
   - `renderDeleteAlert`: A function to render the delete alert modal.
   - `getCollapseButtonIcon`: A function to determine the icon for the collapse/expand button.
   - `maybeRenderShowCollapseButton`: A function to conditionally render the collapse/expand button.
   - `renderFrontImage` and `renderBackImage`: Functions to render the front and back images of the movie.
   - `renderClickableIcons` and `maybeRenderAliases`: Functions to render clickable icons and aliases respectively.
   - `setRating`: A function to set the rating of the movie.
   - `renderTabs`, `maybeRenderDetails`, `maybeRenderEditPanel`, `maybeRenderCompressedDetails`, and `maybeRenderHeaderBackgroundImage`: Functions to conditionally render tabs, details panel, edit panel, compressed details panel, and header background image respectively.

6. **Rendering**:
   - The component renders various elements including movie details, images, buttons, and panels based on the component's state and props.

### Example Modification:

```jsx
// Example modification: Changing the rating system from stars to a numerical scale

// Inside ConfigurationContext, change the ratingSystemOptions
// from:
// ratingSystemOptions: {
//   type: 'stars',
//   // other options...
// }
// to:
// ratingSystemOptions: {
//   type: 'number',
//   // other options...
// }
```
Expected Outcome: The rating system for movies will switch from displaying stars to a numerical scale.