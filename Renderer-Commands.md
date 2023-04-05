# Commands
Commands are used to allow for control of the renderer from the surrounding application. They are called on the `GolfRenderer` object, for example:

```typescript
let renderer = new RendererCore.GolfRenderer();

renderer.load(golf_file_bytes);
renderer.identify([12,34,68]);

renderer.close();
```

The currently supported commands are:

### `load(golf: Uint8Array): void`

Load a .golf file from raw bytes. This command will unload the previously loaded model.

The file must be passed in as a Uint8Array containing the raw bytes of the model. Depending on the package being used for API requests this may require an option to be set to prevent JS turning the body into a string. For example, for Axios, the config option responseType must be set to 'arraybuffer'.

.golf files can be created by sending step files to the [AI-NC API](https://github.com/AI-NC/web-renderer/wiki/Getting-.golf-Files).

### `focus(ids: Uint32Array): void`

Focus the provided faces and edges.

Focus is a stronger highlight than identify. It applies greater opacity to other faces, and overwrites all other focus and identify commands.

Sending a focus event with an empty vector will clear all focus and identify events.

The ID of faces and edges are emitted by 'on_select' events when a user interacts with the model.

**NOTE: This event has been temporarily disabled**

### `identify(ids: Uint32Array): void`

Highlight the provided faces and edges.

Identify is a weaker highlight than focus. It applies a lower opacity to other faces, and only overwrites other identify commands.

Sending an Identify event with an empty vector will clear all identify events.

The ID of faces and edges are emitted by 'on_select' events when a user interacts with the model.

**NOTE: This event has been temporarily disabled**

### `close(): void`

The close function **MUST** be called when the canvas element the renderer is drawing to is unloaded. Otherwise the renderer will crash and cannot be relaunched without refreshing the window.