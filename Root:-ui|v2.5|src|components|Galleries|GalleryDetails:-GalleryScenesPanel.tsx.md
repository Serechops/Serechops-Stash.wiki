## `GalleryScenesPanel.tsx`

The `GalleryScenesPanel.tsx` file contains a React functional component `GalleryScenesPanel` responsible for rendering a panel of scenes associated with a gallery. Here's a breakdown of its structure and functionality:

1. **Component Props**:
   - `scenes`: An array of `SlimSceneDataFragment` objects containing scene data associated with the gallery.

2. **Rendering Scenes**:
   - Maps over the `scenes` array and renders a `SceneCard` component for each scene.
   - Passes each scene data (`scene`) as a prop to the `SceneCard` component.
   - Assigns a unique key to each rendered `SceneCard` component using the scene's `id`.

3. **SceneCard Component**:
   - The `SceneCard` component is imported from `"src/components/Scenes/SceneCard"`.
   - It is assumed that the `SceneCard` component is responsible for rendering details of a single scene.

### Example Modification:

Let's say you want to add a button to navigate to the full details of each scene when clicked. Here's how you can modify the script:

```typescript
import { Link } from "react-router-dom";

// Modify the rendering logic inside the component
return (
  <div className="container gallery-scenes">
    {scenes.map((scene) => (
      <div key={scene.id} className="scene-card">
        <SceneCard scene={scene} />
        <Link to={`/scenes/${scene.id}`} className="btn btn-primary">
          View Details
        </Link>
      </div>
    ))}
  </div>
);
```
### Explanation:

1. Link Component:
* Import Link component from "react-router-dom" to create a navigation link.
* The Link component enables navigation to the full details of each scene.

2. Rendering Modification:
* Wrap each SceneCard component and a "View Details" button inside a <div> element with a unique key.
* Add a Link component with the URL path to the full scene details page (/scenes/${scene.id}).
* The "View Details" button is displayed as a link, allowing users to navigate to the full details of each scene.
