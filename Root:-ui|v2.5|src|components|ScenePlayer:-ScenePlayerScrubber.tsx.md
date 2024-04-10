## `ScenePlayerScrubber.tsx`

This file contains a React component called `ScenePlayerScrubber`, which is used as a scrubber for navigating through scenes in a video player.

### Props:

- `file`: Represents video file data.
- `scene`: Represents scene data.
- `time`: Represents the current time in the video.
- `onSeek`: Callback function triggered when seeking to a specific time in the video.
- `onScroll`: Callback function triggered when scrolling within the scrubber.

### Component Structure and Functionality:

1. **Initialization**:
   - The component initializes various references (`contentEl`, `indicatorEl`, `sliderEl`, `mouseDown`, `lastMouseEvent`, `startMouseEvent`, `velocity`, `prevTime`, `_width`, `position`) and state variables (`width`, `scrubWidth`, `spriteItems`).

2. **Effect Hooks**:
   - There are several `useEffect` hooks that handle:
     - Resizing of the scrubber component.
     - Updating slider position based on player time changes.
     - Adding and removing event listeners for mouse events.
     - Fetching and updating sprite information based on scene paths.

3. **Mouse Event Handlers**:
   - Functions like `onMouseDown`, `onMouseMove`, and `onMouseUp` handle mouse events for dragging and seeking within the scrubber.

4. **Seeking and Scrolling**:
   - Functions like `setPosition`, `goBack`, and `goForward` handle seeking to specific times within the video.

5. **Rendering**:
   - The component renders buttons for backward and forward navigation.
   - It renders the scrubber content including scene markers, sprites, and the slider.

### Example Modification:

Suppose you want to add a feature to display the current time as a tooltip when hovering over the scrubber slider.

```jsx
// Inside the renderSprites function, add the following JSX:

<span className="scrubber-item-time" title={`Current Time: ${TextUtils.secondsToTimestamp(time)}`}>
  {sprite.time}
</span>
```

This modification adds a tooltip to each sprite item displaying the current time when hovered over.

```
// Updated renderSprites function:

function renderSprites() {
  if (!scene.paths.vtt) return;

  return spriteItems?.map((sprite, index) => {
    return (
      <div
        key={index}
        className="scrubber-item"
        style={sprite.style}
        data-sprite-item-id={index}
      >
        <span className="scrubber-item-time" title={`Current Time: ${TextUtils.secondsToTimestamp(time)}`}>
          {sprite.time}
        </span>
      </div>
    );
  });
}
```

### Explanation:
This modification enhances the user experience by providing a tooltip displaying the current time when hovering over each sprite item in the scrubber. It utilizes the `title` attribute to add the tooltip text, which is dynamically generated based on the current time in the video converted to a human-readable timestamp using the `TextUtils.secondsToTimestamp` function.