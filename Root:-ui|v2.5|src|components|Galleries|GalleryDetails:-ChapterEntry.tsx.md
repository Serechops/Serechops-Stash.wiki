## `ChapterEntry.tsx`

Contains a React functional component `ChapterEntries` used to display a list of gallery chapters. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-intl, and react-bootstrap.

2. **Props**:
   - `galleryChapters`: An array of `GQL.GalleryChapterDataFragment` representing the gallery chapters to be displayed.
   - `onClickChapter`: A function triggered when a chapter is clicked, taking the image index of the chapter as a parameter.
   - `onEdit`: A function triggered when the edit button for a chapter is clicked, taking the chapter data as a parameter.

3. **ChapterEntries Component**:
   - This component iterates over the `galleryChapters` array to create chapter cards for each chapter.
   - If `galleryChapters` is empty or null, it returns an empty div.
   - Otherwise, it maps each `galleryChapters` item to a chapter card containing:
     - A horizontal line (`<hr />`) to separate chapters.
     - Two buttons wrapped in a row:
       - The first button displays the chapter title and image index. It triggers the `onClickChapter` function when clicked.
       - The second button displays the "Edit" action text using `FormattedMessage` and triggers the `onEdit` function when clicked.
       - The edit button is aligned to the right (`ml-auto`) using Bootstrap classes.

4. **Example Usage**:

```jsx
import { ChapterEntries } from "./ChapterEntry";

// Inside a React component
const galleryChapters = [
  { id: 1, title: "Chapter 1", image_index: 1 },
  { id: 2, title: "Chapter 2", image_index: 2 },
  // More chapter objects...
];

<ChapterEntries 
  galleryChapters={galleryChapters} 
  onClickChapter={(imageIndex) => console.log("Clicked chapter with image index:", imageIndex)} 
  onEdit={(chapter) => console.log("Edit chapter:", chapter)} 
/>
```
### Explanation:

This will render a list of chapter cards with buttons to view and edit each chapter.
