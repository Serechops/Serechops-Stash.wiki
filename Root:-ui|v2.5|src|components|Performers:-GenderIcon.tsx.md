## `GenderIcon.tsx`

This file contains a React functional component `GenderIcon` used to display gender icons based on the provided gender enum. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, Font Awesome icons, and react-intl.

2. **Props**:
   - `gender`: An optional parameter of type `GQL.GenderEnum` representing the gender of the icon to be displayed.
   - `className`: An optional parameter representing additional CSS classes to be applied to the icon.

3. **Rendering**:
   - The component conditionally renders a Font Awesome icon based on the provided `gender` prop.
   - If `gender` is provided, it selects the appropriate icon (`faMars` for Male, `faVenus` for Female, `faTransgenderAlt` for Other).
   - The icon's title is internationalized using `react-intl` based on the provided `gender`.
   - The rendered icon is wrapped in a `FontAwesomeIcon` component.

4. **Localization**:
   - The title of the icon is localized using `intl.formatMessage({ id: "gender_types." + gender })`, where `gender` is the provided gender enum.

5. **Default Behavior**:
   - If `gender` is not provided, the component returns `null`, indicating no icon should be rendered.

### Example Usage:

```jsx
import GenderIcon from "./GenderIcon";
import { GQL } from "src/core/generated-graphql";

// Inside a React component
<GenderIcon gender={GQL.GenderEnum.Male} className="male-icon" />
```

### Explanation:
This will render a male gender icon with the specified CSS class.