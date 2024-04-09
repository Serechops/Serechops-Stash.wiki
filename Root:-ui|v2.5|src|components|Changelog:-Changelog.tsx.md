## `Changelog.tsx`

This TypeScript/React component (`Changelog.tsx`) renders a changelog for Stash. It fetches changelog data from local storage using the `useChangelogStorage` hook and then maps over an array of release data to render individual versions along with their respective changelog entries.

#### Features:
- **Dynamic Version Loading**: Imports markdown files for each version dynamically based on their version numbers.
- **Local Storage**: Uses the `useChangelogStorage` hook to manage the open/closed state of each version entry in local storage.
- **Version Sorting**: Sorts the releases array in descending order based on version numbers.
- **Version Component**: Utilizes the `Version` component to render each version entry along with its corresponding markdown content.
- **MarkdownPage Component**: Renders the markdown content for each version entry using the `MarkdownPage` component.

#### Example Usage:

```tsx
import React from "react";
import { useChangelogStorage } from "src/hooks/LocalForage";
import Version from "./Version";
import { MarkdownPage } from "../Shared/MarkdownPage";

const Changelog: React.FC = () => {
  // Fetch changelog data from local storage
  const [{ data, loading }, setOpenState] = useChangelogStorage();

  // Current stash version and build time
  const stashVersion = import.meta.env.VITE_APP_STASH_VERSION;
  const buildTime = import.meta.env.VITE_APP_DATE;

  // Extract build date from build time
  let buildDate;
  if (buildTime) {
    buildDate = buildTime.substring(0, buildTime.indexOf(" "));
  }

  // Display loading indicator while data is being fetched
  if (loading) return <></>;

  // Extract open state from local storage data
  const openState = data?.versions ?? {};

  // Update open state for a specific version
  const setVersionOpenState = (key: string, state: boolean) =>
    setOpenState({
      versions: {
        ...openState,
        [key]: state,
      },
    });

  // Array of releases sorted in descending order based on version numbers
  const releases: IStashRelease[] = [
    // List of release objects...
  ];

  return (
    <div className="changelog">
      <h1 className="mb-4">Changelog:</h1>
      {releases.map((r) => (
        <Version
          key={r.version}
          version={r.version}
          date={r.date}
          openState={openState}
          setOpenState={setVersionOpenState}
          defaultOpen={r.defaultOpen}
        >
          <MarkdownPage page={r.page} />
        </Version>
      ))}
    </div>
  );
};

export default Changelog;
```

### Explanation

In this example, the Changelog component fetches changelog data from local storage, then maps over an array of release data to render each version entry along with its corresponding markdown content using the Version and MarkdownPage components.