## `Version.tsx`

This TypeScript/React component (`Version.tsx`) represents a single version entry in the changelog. It renders a collapsible card containing the version number, release date, and changelog content.

#### Features:
- **Collapsible Card**: Utilizes React Bootstrap's `Card` and `Collapse` components to create a collapsible card for each version entry.
- **State Management**: Uses React's `useState` hook to manage the open/closed state of the version card.
- **Update State Function**: Defines an `updateState` function to toggle the open/closed state of the version card and update the open state in the parent component.
- **Date Formatting**: Formats the release date using React Intl's `FormattedDate` component.
- **Default Open State**: Allows specifying a default open state for the version card.
- **Icon**: Displays a down or up arrow icon to indicate the open/closed state of the card.

#### Example Usage:

```tsx
import { faAngleDown, faAngleUp } from "@fortawesome/free-solid-svg-icons";
import React, { useState } from "react";
import { Button, Card, Collapse } from "react-bootstrap";
import { FormattedDate, FormattedMessage } from "react-intl";
import { Icon } from "src/components/Shared/Icon";

interface IVersionProps {
  version: string;
  date?: string;
  defaultOpen?: boolean;
  setOpenState: (key: string, state: boolean) => void;
  openState: Record<string, boolean>;
}

const Version: React.FC<IVersionProps> = ({
  version,
  date,
  defaultOpen,
  openState,
  setOpenState,
  children,
}) => {
  const [open, setOpen] = useState(
    defaultOpen ?? openState[version + date] ?? false
  );

  const updateState = () => {
    setOpenState(version + date, !open);
    setOpen(!open);
  };

  return (
    <Card className="changelog-version">
      <Card.Header>
        <h4 className="changelog-version-header d-flex align-items-center">
          <Button onClick={updateState} variant="link">
            <Icon icon={open ? faAngleUp : faAngleDown} className="mr-3" />
            {version} (
            {date ? (
              <FormattedDate value={date} timeZone="utc" />
            ) : (
              <FormattedMessage
                defaultMessage="Development Version"
                id="developmentVersion"
              />
            )}
            )
          </Button>
        </h4>
      </Card.Header>
      <Card.Body>
        <Collapse in={open}>
          <div className="changelog-version-body markdown">{children}</div>
        </Collapse>
      </Card.Body>
    </Card>
  );
};

export default Version;
```

#### Explanation:

This example demonstrates the Version component, which renders a collapsible card for a single version entry in the changelog. It allows users to toggle the visibility of the changelog content by clicking on the version header.
