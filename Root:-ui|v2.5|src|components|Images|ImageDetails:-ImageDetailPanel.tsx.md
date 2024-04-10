## `ImageDetailPanel.tsx`

The `ImageDetailPanel.tsx` file contains a React functional component responsible for rendering detailed information about an image. It displays various details such as image metadata, tags, performers, galleries, rating, resolution, creation and update timestamps, scene code, and photographer information.

1. **Rendering Image Details**:
   - Displays the image title, date, rating, resolution, creation and update timestamps, scene code, and photographer information if available.
   - The title is truncated to fit the available space.
   - The date is formatted using the `FormattedDate` component from `react-intl`.
   - The rating is displayed using the `RatingSystem` component.
   - Timestamps are formatted using `TextUtils.formatDateTime`.

2. **Rendering Tags, Performers, and Galleries**:
   - Displays the tags associated with the image as clickable links.
   - Displays the performers associated with the image as performer cards.
   - Displays the galleries associated with the image as clickable links.

3. **Responsive Design**:
   - Adjusts the layout based on screen size using Bootstrap grid classes.
   - The image details width is set to 9 columns on larger screens (`col-xl-9`) and 12 columns on smaller screens (`col-12`).
   - Studio logo is displayed on smaller screens if available.

### Example Modification:

Let's say you want to add a button to copy the scene code to the clipboard. Here's how you can modify the `ImageDetailPanel` component to include a copy button:

```typescript
import React from "react";
import { useState } from "react";
import { Button } from "react-bootstrap";
import { FormattedMessage } from "react-intl";

interface IImageDetailProps {
  image: GQL.ImageDataFragment;
}

export const ImageDetailPanel: React.FC<IImageDetailProps> = (props) => {
  const [copied, setCopied] = useState(false);

  const copyToClipboard = () => {
    navigator.clipboard.writeText(props.image.code);
    setCopied(true);
    setTimeout(() => setCopied(false), 3000); // Reset copied state after 3 seconds
  };

  return (
    <>
      <h6>
        <FormattedMessage id="scene_code" />: {props.image.code}{" "}
        <Button variant="primary" size="sm" onClick={copyToClipboard}>
          {copied ? (
            <FormattedMessage id="copied" />
          ) : (
            <FormattedMessage id="copy" />
          )}
        </Button>
      </h6>
      {/* Existing content continues */}
    </>
  );
};
```

### Explanation:

This modification adds a button next to the scene code to copy it to the clipboard. Clicking the button copies the scene code and shows a "Copied" message briefly.