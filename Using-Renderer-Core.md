# AI-NC Web Renderer Core
This wiki provides information on how to use the AI-NC Web Renderer Core package. This package contains the Wasm and JS/TS bindings for AI-NC's Web .golf renderer.

## Importing the wasm package
To run Wasm, the package must be asynchronously downloaded and initialized at run time. To achieve this, you must call the `RendererCore.default()` function, which will download the .wasm and prepare it to be run.

```typescript
import * as RendererCore from "@ai-nc/renderer-core";

await RendererCore.default(); // This command will download the .wasm and prepare it to be run
```

This function must complete **BEFORE** any other types or functions from RendererCore are used. However, it must only be done once per page refresh. This means RendererCore.default() could be called at the root App level, and renderers could be created at will without having to worry about loading times. It is not recommended to block the loading of the page by awaiting this call as it takes a second to load.

## Initializing the Renderer
To use the renderer, a canvas must be created in the DOM tree BEFORE the renderer object is created. The canvas must have the id renderer-canvas. Currently, only one renderer and canvas can exist at a time.

```html
<div style="width: 100%; height: 100%">
  <canvas id="renderer-canvas"></canvas>
</div>
```

The canvas and renderer will fill the size of the div containing it. It is also highly recommended to disable the context menu for this canvas as it will break right-click panning. This can be done by adding the attributes:

```javascript
// In react
onContextMenu={(e) => e.preventDefault()}
// In Vue
@contextmenu="$event.preventDefault()"
```

Before starting the renderer, a function must be mounted to the window to allow the renderer to send messages and data to the surrounding application. This function must be mounted directly to the window and called `renderer_event_listener`:

```typescript
window.renderer_event_listener = (event: String, data?: any) => {
  /// Do something with the event!
};
```

The details of these events and the accompanying data are in the [events section](https://github.com/AI-NC/web-renderer/wiki/Renderer-Commands).

## Opening and Closing the Renderer

Once the canvas is loaded, and the event listener is mounted to the window, the renderer can now be loaded. This is done by creating a new `RendererCore.GolfRenderer` Object. This object should then be saved as it is used to send commands from the surrounding application to the renderer.

```typescript
let renderer = new RendererCore.GolfRenderer(golf, print_debug_info);
```

Up to two arguments can be supplied to the renderer. `print_debug_info` logs a variety of useful info to the console, and it is highly recommended to enable this option during development, then disable it for production builds.

`golf` is a Uint8Array containing the raw bytes of a model to be rendered as soon as the renderer is loaded. For details on the structure of this array, see the load command below.

**BEFORE** the canvas is removed from the DOM tree, the renderer must be closed, or it will not be able to reopen without refreshing the page. This can be done with the close command.

```typescript
renderer.close();
```