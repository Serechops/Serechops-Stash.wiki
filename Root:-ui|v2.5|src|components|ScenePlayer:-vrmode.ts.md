## `vrmode.ts`

This file provides a plugin for Video.js that enables virtual reality (VR) mode functionality.

### Structure and Functionality:

1. **Imports**:
   - Imports Video.js and necessary types for VR mode.
   - Also imports the `videojs-vr` plugin for VR functionality.

2. **Interfaces and Enums**:
   - `VRMenuOptions`: Defines options for the VR menu plugin, such as whether to show the VR button.
   - `VRType`: Enumerates different types of VR projections, including LR180, TB360, Mono360, and Off.

3. **Utility Functions**:
   - `isVrDevice()`: Checks if the current device supports VR using user agent detection.

4. **VRMenuItem Class**:
   - Represents an individual VR menu item with selectable functionality.

5. **VRMenuButton Class**:
   - Represents the VR menu button that contains VR menu items.
   - Allows users to select different VR projection types.

6. **VRMenuPlugin Class**:
   - Initializes the VR menu plugin.
   - Handles VR menu events and updates VR projection based on user selection.
   - Adds or removes the VR menu button from the Video.js player control bar based on configuration.

7. **Plugin Registration**:
   - Registers the VRMenuButton and VRMenuPlugin components with Video.js.
   - Extends Video.js player interface to include the `vrMenu` method for accessing the VR menu plugin.

### Example Modification:

You can modify the VR menu plugin to include additional VR projection types or customize the VR menu appearance.

```typescript
// Add a new VR projection type
enum VRType {
  ...
  Custom = "Custom Projection",
}

// Add a corresponding projection type
const vrTypeProjection: Record<VRType, ProjectionType> = {
  ...
  [VRType.Custom]: "custom_projection",
};
```

### Explanation:
The modification extends the VR mode functionality by introducing a new VR projection type called "Custom Projection." It also adds the corresponding projection type in the `vrTypeProjection` object. This enhancement allows users to define and utilize custom VR projections tailored to specific use cases or VR devices.