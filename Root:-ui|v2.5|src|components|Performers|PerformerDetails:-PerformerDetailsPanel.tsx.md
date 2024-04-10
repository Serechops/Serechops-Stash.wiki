## `PerformerDetailsPanel.tsx`

This file contains two React functional components: `PerformerDetailsPanel` and `CompressedPerformerDetailsPanel`, responsible for rendering performer details.

### `PerformerDetailsPanel` Component:
- This component renders various details about a performer, such as gender, age, country, ethnicity, hair color, eye color, height, weight, penis length, circumcised status, measurements, and fake tits.
- It also renders additional details such as tattoos, piercings, career length, details, tags, and stash IDs.
- Utilizes the `DetailItem` component to display individual details.
- Conditionally renders certain details based on the availability of data.
- Provides a function `maybeRenderExtraDetails()` to conditionally render additional details based on the collapse state.
- Utilizes the `useIntl` hook for internationalization.

### `CompressedPerformerDetailsPanel` Component:
- This component renders a compressed version of performer details.
- It displays the performer's name, gender, age, and country.
- Provides a function `scrollToTop()` to scroll to the top of the page when the performer's name is clicked.
- Utilizes the `useIntl` hook for internationalization.

### Example Usage:
```jsx
<PerformerDetailsPanel performer={performer} collapsed={false} fullWidth={true} />
<CompressedPerformerDetailsPanel performer={performer} />
```

### Explanation:
In these examples, the `PerformerDetailsPanel` and `CompressedPerformerDetailsPanel` components are used to render performer details with different configurations.