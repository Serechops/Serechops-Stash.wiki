## `GalleryFileInfoPanel.tsx`

This file contains two React components: `FileInfoPanel` and `GalleryFileInfoPanel`.

- **Props**:
  - `folder`: Information about the folder.
  - `file`: Information about the gallery file.
  - `primary`: Boolean indicating whether the file is primary.
  - `ofMany`: Boolean indicating if there are multiple files.
  - `onSetPrimaryFile`: Function to set the file as primary.
  - `onDeleteFile`: Function to delete the file.
  - `loading`: Boolean indicating if the component is in a loading state.

- **Functionality**:
  - Renders information about the file or folder, including checksum, path, and modification time.
  - Provides buttons to set the file as primary or delete the file if there are multiple files.

### GalleryFileInfoPanel

- **Props**:
  - `gallery`: Information about the gallery.

- **State**:
  - `loading`: Boolean indicating if the component is in a loading state.
  - `deletingFile`: Information about the file being deleted.

- **Functionality**:
  - Renders information about the gallery's files and URLs.
  - If there are multiple files, displays an accordion with file details including path, modification time, and primary status.
  - Provides functionality to set a file as primary or delete a file.
  - Utilizes `DeleteFilesDialog` for confirming file deletion.

### Example

```jsx
import React from "react";
import { GalleryFileInfoPanel } from "./GalleryFileInfoPanel";

const MyComponent = () => {
  const galleryData = {...}; // Your gallery data here

  return (
    <GalleryFileInfoPanel gallery={galleryData} />
  );
};

export default MyComponent;
```

### Explanation

This example demonstrates how to use the GalleryFileInfoPanel component within another component (MyComponent). When rendered, it displays information about the gallery's files and URLs, allowing users to interact with the files such as setting a file as primary or deleting a file.