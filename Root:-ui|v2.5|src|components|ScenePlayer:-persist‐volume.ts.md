## `persist‐volume.ts`

The `persist-volume.ts` file contains a TypeScript class `PersistVolumePlugin` that serves as a plugin for the video.js library. This plugin enables the persistence of volume settings across sessions using the `localForage` library, which provides a simple API for persistent storage.

1. **Interfaces**:
   - `IPersistVolumeOptions`: Defines the options that can be passed to the plugin, including an `enabled` flag.

2. **PersistVolumePlugin Class**:
   - Constructor: Initializes the plugin by setting up event listeners for volume changes. It also initializes the `enabled` property based on the provided options or defaults to `true`.
   - `ready` method: Retrieves the stored volume level and mute state from local storage using `localForage` and applies them to the player when it's ready.

3. **Integration with video.js**:
   - The plugin is registered with video.js using `videojs.registerPlugin`.
   - The plugin is extended to the `VideoJsPlayer` interface to provide easy access to the plugin methods.

### Example Modification:

Suppose you want to modify the `PersistVolumePlugin` class to store volume settings in session storage instead of local storage. You can add a new option `storageType` to specify the storage type. Then, you can update the implementation to use session storage accordingly.

```typescript
import videojs, { VideoJsPlayer } from "video.js";
import localForage from "localforage";

const levelKey = "volume-level";
const mutedKey = "volume-muted";

interface IPersistVolumeOptions {
  enabled?: boolean;
  storageType?: "local" | "session"; // New option for storage type
}

class PersistVolumePlugin extends videojs.getPlugin("plugin") {
  enabled: boolean;
  storageType: "local" | "session";

  constructor(player: VideoJsPlayer, options?: IPersistVolumeOptions) {
    super(player, options);

    this.enabled = options?.enabled ?? true;
    this.storageType = options?.storageType ?? "local"; // Default to local storage

    player.on("volumechange", () => {
      if (this.enabled) {
        const storage = this.storageType === "session" ? sessionStorage : localStorage;
        storage.setItem(levelKey, player.volume());
        storage.setItem(mutedKey, player.muted());
      }
    });

    player.ready(() => {
      this.ready();
    });
  }

  private ready() {
    const storage = this.storageType === "session" ? sessionStorage : localStorage;
    
    const volumePromise = storage.getItem<number>(levelKey);
    const mutedPromise = storage.getItem<boolean>(mutedKey);

    Promise.all([volumePromise, mutedPromise]).then(([volume, muted]) => {
      if (volume !== null) {
        this.player.volume(volume);
      }
      if (muted !== null) {
        this.player.muted(muted);
      }
    });
  }
}
```

### Explanation:
With this modification, you can specify whether to store volume settings in local storage or session storage by providing the `storageType` option. The plugin will use the specified storage type accordingly. This allows for more flexibility in managing persistent volume settings.