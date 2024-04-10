## `ImageRecommendationRow.tsx`

The `ImageRecommendationRow.tsx` file contains a React component for displaying a row of image recommendations. It fetches image data based on the provided filter and renders a slider component with image cards.

1. **Props**:
   - `isTouch`: A boolean flag indicating whether the user's device supports touch interactions.
   - `filter`: An instance of `ListFilterModel` used to filter the images.
   - `header`: The header text for the recommendation row.

2. **ImageRecommendationRow Component**:
   - Utilizes the `useFindImages` hook from `StashService` to fetch image data based on the provided filter.
   - Determines the number of image cards to display in the slider based on the fetched data or the filter's items per page value.
   - Renders a `RecommendationRow` component to contain the slider of image cards.
   - Renders a link to view all images matching the filter criteria.
   - Renders a `Slider` component from the `@ant-design/react-slick` library to display the image cards in a carousel/slider format.
   - Uses `getSlickSliderSettings` to configure the settings for the slider, such as the number of slides to show and touch support.
   - During loading, renders placeholder skeleton cards to maintain the layout.
   - Renders individual `ImageCard` components for each image fetched from the API.

### Example Modification:

Let's say you want to add a loading spinner while the images are being fetched. Here's how you can modify the `ImageRecommendationRow` component:

```typescript
import { Spin } from "antd";

// Inside the ImageRecommendationRow component, before the return statement, add the following loading spinner:
if (result.loading) {
  return <Spin size="large" />;
}

// Also, adjust the loading check in the Slider component:
{result.loading
  ? [...Array(props.filter.itemsPerPage)].map((i) => (
      <div key={`_${i}`} className="image-skeleton skeleton-card"></div>
    ))
  : result.data?.findImages.images.map((i) => (
      <ImageCard key={i.id} image={i} zoomIndex={1} />
    ))}
```

### Explanation:

1. Loading Spinner:
* Adds an antd Spin component to display a loading spinner while the images are being fetched.
* Checks if result.loading is true, indicating that data is still being fetched, and renders the loading spinner in such cases.

2. Adjustment in Slider:
* Adjusts the condition for rendering skeleton cards and image cards inside the Slider component to handle the loading state properly.
* While loading, renders placeholder skeleton cards to maintain the layout.
* Once the data is fetched, renders individual ImageCard components for each image.

This modification enhances the `ImageRecommendationRow` component by providing visual feedback to users while the images are being fetched.