# DEPRICATED: This package is no longer supported

### See the [renderer-react-demo](https://github.com/AI-NC/renderer-react-demo) for the new method of using the AI-NC renderer.

# Commands
Commands are used to allow for control of the renderer from the surrounding application. They are called on the `GolfRenderer` object, for example:

```typescript
let renderer = new RendererCore.GolfRenderer();

renderer.load(golf_file_bytes);

renderer.close();
```

_Although this snippet does not include it it is recommended to wait for the renderer to emit a **[Renderer Loaded](https://github.com/AI-NC/web-renderer/wiki/Renderer-Events#renderer-loaded-event-renderer_loaded-data-undefined)** event before sending any commands_

## The currently supported commands are:

### `load(golf: Uint8Array): void`

Load a .golf file from raw bytes. This command will unload the previously loaded model.

The file must be passed in as a Uint8Array containing the raw bytes of the model. Depending on the package being used for API requests this may require an option to be set to prevent JS turning the body into a string. For example, for Axios, the config option responseType must be set to 'arraybuffer'.

.golf files can be created by sending step files to the [AI-NC API](https://github.com/AI-NC/web-renderer/wiki/Getting-.golf-Files).

### `focus(ids: [String]): void`

Focus the provided faces and edges.

Focus is a stronger highlight than identify. It applies greater opacity to other faces, and overwrites all other focus and identify commands.

Sending a focus event with an empty vector will clear all focus and identify events.

The ID of faces and edges are emitted by 'on_select' events when a user interacts with the model.

### `identify(ids: [String]): void`

Highlight the provided faces and edges.

Identify is a weaker highlight than focus. It applies a lower opacity to other faces, and only overwrites other identify commands.

Sending an Identify event with an empty vector will clear all identify events.

The ID of faces and edges are emitted by 'on_select' events when a user interacts with the model.

### `close(): void`

The close function **MUST** be called when the canvas element the renderer is drawing to is unloaded. Otherwise the renderer will crash and cannot be relaunched without refreshing the window.

# Commands when using the react component

The react component has some quality of life additions. Namely that close() will be automatically called as the component is unmounted. The other commands can be called using their respective functions on the `AINCRenderer` component.

**When mounting the renderer:**
```html
<div style={{ width: "100%", height: "100%" }}>
  <AINCRenderer update_function={update_function} ref={a_react_ref} ></AINCRenderer>
</div>
```

**To send a command**
```typescript
let renderer = (a_react_ref as React.RefObject<AINCRenderer>).current
if (!renderer) {
    console.warn(`Tried to load model before react component was mounted`);
    return;
}
renderer.load(new Uint8Array(response.data));
```

_A full example can be seen in [renderer-react/App.tsx](https://github.com/AI-NC/web-renderer/blob/main/renderer-react/src/App.tsx)_

