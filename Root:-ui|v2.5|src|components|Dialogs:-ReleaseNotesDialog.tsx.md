## `ReleaseNotesDialog.tsx`

The `ReleaseNotesDialog` component in TypeScript/React is responsible for rendering a modal dialog displaying release notes. It takes an array of release notes objects (`notes`) and allows users to view them in a formatted manner.

#### Features:
- **Modal Component**: Utilizes a custom modal component (`ModalComponent`) for rendering the dialog.
- **Internationalization**: Uses the `react-intl` library (`useIntl`) to support internationalization for header and button text.
- **Markdown Rendering**: Renders release notes content using the `MarkdownPage` component, allowing formatted display of markdown content.
- **Accept Button**: Provides a button to close the dialog.

#### Example Usage:

```tsx
import React from "react";
import { ModalComponent } from "../Shared/Modal";
import { faCogs } from "@fortawesome/free-solid-svg-icons";
import { useIntl } from "react-intl";
import { MarkdownPage } from "../Shared/MarkdownPage";
import { IReleaseNotes } from "src/docs/en/ReleaseNotes";

interface IReleaseNotesDialog {
  notes: IReleaseNotes[];
  onClose: () => void;
}

export const ReleaseNotesDialog: React.FC<IReleaseNotesDialog> = ({
  notes,
  onClose,
}) => {
  const intl = useIntl();

  return (
    <ModalComponent
      show
      icon={faCogs}
      header={intl.formatMessage({ id: "release_notes" })}
      accept={{
        onClick: onClose,
        text: intl.formatMessage({ id: "actions.close" }),
      }}
    >
      <div className="m-n3">
        {notes
          .map((n, i) => (
            <div key={i} className="m-3">
              <h3>{n.version}</h3>
              <MarkdownPage page={n.content} />
            </div>
          ))
          .reduce((accu, curr) => (
            <>
              {accu}
              <hr />
              {curr}
            </>
          ))}
      </div>
    </ModalComponent>
  );
};

export default ReleaseNotesDialog;
```

### Explanation: 

This example illustrates the ReleaseNotesDialog component, which displays release notes in a modal dialog. Users can view the release notes for different versions and close the dialog when finished.

