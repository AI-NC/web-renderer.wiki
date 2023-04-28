# DEPRICATED: This package is no longer supported

### See the [renderer-react-demo](https://github.com/AI-NC/renderer-react-demo) for the new method of using the AI-NC renderer.

# Listening for Renderer Events

The renderer uses a callback function in order to communicate with the rest of the application. This function has the signature:

```typescript
(event: String, data?: any) => void
```

Where `event` is a string specifying the event that was emitted, and `data` is any accompanying data to that event.

## Mounting the callback function

The callback function must be passed to the renderer when it is created, and cannot be changed without re-creating the renderer.

```typescript
let renderer = new RendererCore.GolfRenderer(update_function);
```

if the update function is a method of the calling object is necessary to wrap it in a closure to make sure `this` actually works:

```typescript
class MyClass {
  handleEvent(event: String, data?: any) {
    // Some method that uses MyClass.this
  }

  constructor() {
    // Here we are creating wrapping this.handleEvent() in a closure, so the update function
    // can access MyClass from within the renderer
    let update_function = (event: String, data?: any) => this.handleEvent(event, data);

    let renderer = new RendererCore.GolfRenderer(update_function);
  }
}
```

## Events

Currently there are 3 action, and 3 logging events.

### Renderer Loaded `(event: "renderer_loaded", data: undefined)`

Indicates the renderer is loaded and ready to receive commands

### Model Loaded `(event: "model_loaded", data: undefined)`

Indicates the model sent by a **[load event](https://github.com/AI-NC/web-renderer/wiki/Renderer-Commands#loadgolf-uint8array-void)** has finished loading, and it is now possible to send model specific commands

### Face and Edge Selection `(event: "on_select", data: { target?: String, selected: String[] })`

This event is emitted every time a user selects a face or edge, or clicks off the model to clear their selection.

`target` - is an optional field indicating which face was clicked (or none if the user clicked off the model).

`selected` - is an array of all the currently selected faces and edges, or is empty if none are selected.

### Logging events

Logging events are for the renderer to provide operational feedback to your JS/TS application. The data is a string containing the information.

`(event: "Info", data: String )` - The renderer has information to log, primarily helpful in development.

`(event: "Warning", data: String )` - The renderer has run into a recoverable problem and will continue.

`(event: "Error", data: String )` - The renderer has run into an un-recoverable problem.

# Events when using the react component

Events work exactly the same way with the react component, except the listener function is passed in as a property of the component:

```typescript
export default class App extends Component {
  // ...Component logic...

  render(): ReactNode {
    // We still need to make wrap our update function in a closure
    let update_function = (event: String, data?: any) => this.update(event, data);

    return (
      <div style={{ width: "100%", height: "100%" }}>
        <AINCRenderer update_function={update_function} ref={this.state.renderer} ></AINCRenderer>
      </div>
    );
  }
}
```

_A full example can be seen in [renderer-react/App.tsx](https://github.com/AI-NC/web-renderer/blob/main/renderer-react/src/App.tsx)_
