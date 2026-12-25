# CreativeEngine

## Plugin Management

### addPlugin()

Add and initialize a plugin to the engine.
The engine tracks the plugin only when its `initialize` succeeds. A plugin with the same name as an
added one is added too.

```typescript
addPlugin(plugin: EnginePlugin): Promise<void>
```

**Parameters:**
- `plugin` - The plugin to add and initialize.

### removePlugin()

Remove a plugin and wait for its `dispose`.
When several added plugins have the name, the engine removes the last one added. The plugin is removed
even when its `dispose` throws.

```typescript
removePlugin(name: string): Promise<boolean>
```

**Parameters:**
- `name` - The name of the plugin to remove.

**Returns:** A promise that resolves to `true` when a plugin with the name was found.

### getPlugins()

List the added plugins, in the order they were added.

```typescript
getPlugins(): ReadonlyArray<{
    name: string;
    version: string;
  }>
```

**Returns:** The name and version of each added plugin.

## Experimental Features

Experimental APIs that may change or be removed in future versions.

### unstable_setVideoExportInactivityTimeout()

Configure the timeout for video export inactivity detection.
Some browsers exhibit a bug where support for certain video codecs is
offered, but when attempting to decode or encode in these codecs, the
request will simply never return. We detect that situation using a
timeout. To prevent this mechanism from triggering in situations where the
export simply takes long because of a slow device, you can configure the
timeout here.

```typescript
unstable_setVideoExportInactivityTimeout(timeout: number): void
```

**Parameters:**
- `timeout` - Timeout in milliseconds. Defaults to 10 seconds.

### unstable_setExportInactivityTimeout()

Configure the timeout for block-exports in WebWorkers.
If exporting a block hangs because resources take too long to initialize,
the export will be aborted after this many ms.

```typescript
unstable_setExportInactivityTimeout(timeout: number): void
```

**Parameters:**
- `timeout` - Timeout in milliseconds (default: 10 000)

## Engine Management

### setWheelEventTarget()

Install the mousewheel event handler for the CreativeEngine on a different element than the canvas.
This can be useful if you are rendering HTML elements on top of the canvas
and want to scroll the canvas when the mouse is over those elements.

```typescript
setWheelEventTarget(target: HTMLElement): () => void
```

**Parameters:**
- `target` - The HTML element to attach the wheel event handler to.

**Returns:** A function that removes the event handler from the target and adds it back to the canvas.

### element()

Access the canvas element used by the CreativeEngine.
It is `undefined` when `init` got a `canvas`, and in a Web Worker, where the engine draws into an
`OffscreenCanvas` because a worker has no DOM.

```typescript
get element(): HTMLCreativeEngineCanvasElement | undefined
```

**Returns:** The element value.

### dispose()

Dispose the engine and clean up all resources.
First calls the `dispose` of each added plugin, newest first, without waiting for a returned promise.
A call that still waits on the engine, such as a load or an export, rejects with an
`EngineError` of code `ASYNC.OPERATION_CANCELLED`. A video or audio export that is still
rendering stops.

```typescript
dispose(): void
```

### onFatalError()

Subscribe to the fatal error of this engine.
A fatal error is one that the engine cannot recover from, such as a failed internal check, running out of memory
or a crash of the WebAssembly module. The engine then stops: it renders and updates no more, every call that
waits for it rejects, and every later call throws. All of them use the error that the listener gets, an
`EngineError` with the code `BINDING.ENGINE_FATAL`. The engine also logs it once, through its logger.
The listener runs once, in a microtask after the error. A listener that subscribes after the error gets it too.
Use it to show an error screen, then dispose the engine and create a new one.
A WebAssembly trap, such as an out-of-bounds access, reaches the listener only when it happens in an engine update.
In any other call it throws a `RuntimeError` from that call. A stack overflow in the engine does not reach the
listener, because it looks like one in a callback of your app. An export that runs in a worker has an engine of its
own: when that one crashes, the export rejects with the error of the crash, and this engine keeps working.

```typescript
onFatalError(listener: (error: EngineError) => void): () => void
```

**Parameters:**
- `listener` - Called once with the fatal error.

**Returns:** A function that removes the listener.

### init<C extends Partial<Configuration>>()

Initialize a CreativeEngine with an optional configuration.

```typescript
init<C extends Partial<Configuration>>(config?: C): Promise<
    CreativeEngine &
      (C extends {
        readonly canvas: any;
      }
        ? {
            readonly element: undefined;
          }
        : {
            readonly element: HTMLCreativeEngineCanvasElement;
          })
  >
```

**Parameters:**
- `config` - Optional configuration object for engine initialization.

**Returns:** A promise that resolves to an engine instance.

### getBaseURL()

Returns the configured base URL for the engine's assets.

```typescript
getBaseURL(): string
```

**Returns:** The absolute base URL configured for this engine instance.

## Core APIs

### batch<R>()

Runs many engine calls in one call into the engine, which costs less than calling each one on its own.
The callback queues operations on its `batch` argument, with the names and arguments of the single calls, and
returns their results in any shape: one result, an array or an object. The batch runs the operations in order,
so a later one sees the effect of an earlier one, and gives the same results, events and undo history as the
single calls, unless `options.oneUndoStep` records it as one undo step. An operation can take the block that an
earlier operation returns.
```javascript
const [type, x] = engine.batch((batch) => {
  const block = batch.block.create('graphic');
  batch.block.appendChild(page, block);
  batch.block.setPositionX(block, 100);
  return [batch.block.getType(block), batch.block.getPositionX(block)];
});
```

```typescript
batch<R>(build: (batch: BatchBuilder<Color>) => R,
    options?: BatchOptions): BatchValues<R>
```

**Parameters:**
- `build` - Queues the operations. It runs once, before any operation runs, so it cannot read a result.
- `options` - `oneUndoStep: true` records the whole batch as one undo step.

**Returns:** The value that `build` returns, with each operation result replaced by its value.

### batchSettled<R>()

Runs many engine calls in one call into the engine, as `batch` does, and continues after a failed operation.
Each operation result becomes `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`, in the shape
of `Promise.allSettled`, as single calls that each catch their error would give.

```typescript
batchSettled<R>(build: (batch: BatchBuilder<Color>) => R,
    options?: BatchOptions): BatchSettledValues<R>
```

**Parameters:**
- `build` - Queues the operations, as for `batch`.
- `options` - The options, as for `batch`.

**Returns:** The value that `build` returns, with each operation result replaced by its outcome.

### prepareBatch<R>()

Encodes the operations of a batch once, for many runs with new arguments, which costs less than `batch` for each
run.
The callback queues operations as the callback of `batch` does. Instead of a value, an argument can take a
placeholder of `params`, such as `params.number(0)`, which each run replaces with its argument at that index. The
callback runs once, here, so it must not branch on a placeholder.
```javascript
const move = engine.prepareBatch((batch, params) => {
  batch.block.setPositionX(params.block(0), params.number(1));
  return batch.block.getPositionY(params.block(0));
});
const y = move.run([block, 100]);
move.dispose();
```

```typescript
prepareBatch<R>(build: (batch: BatchBuilder<Color>, params: BatchParameters) => R,
    options?: BatchOptions): PreparedBatch<R>
```

**Parameters:**
- `build` - Queues the operations, as for `batch`, with placeholders from `params`.
- `options` - `oneUndoStep: true` records each run as one undo step.

**Returns:** The prepared batch. Each run gives the same results, events and undo history as the single calls.

## Asset Sources

### addDefaultAssetSources() *(deprecated)*

Register a set of asset sources containing default assets.
Available default asset sources:
- `'ly.img.sticker'` - Various stickers
- `'ly.img.vectorpath'` - Shapes and arrows
- `'ly.img.filter.lut'` - LUT effects of various kinds
- `'ly.img.filter.duotone'` - Color effects of various kinds
These assets are parsed at `\{\{base_url\}\}/<id>/content.json`, where
`base_url` defaults to the IMG.LY CDN.
Each source is created via `addLocalSource` and populated with the parsed assets. To modify the available
assets, you may either exclude certain IDs via `excludeAssetSourceIds` or alter the sources after creation.

```typescript
addDefaultAssetSources({
    baseURL,
    excludeAssetSourceIds
  }?: {
    /**
     * The source of the asset definitions, must be absolute. Defaults to IMG.LY CDN.
     */
    baseURL?: string;

    /** A list of IDs, that will be ignored during load. */
    excludeAssetSourceIds?: DefaultAssetSourceId[];
  }): Promise<void>
```

**Parameters:**
- `options` - Configuration options for loading default asset sources.

**Returns:** A promise that resolves when all asset sources are loaded.

### addDemoAssetSources() *(deprecated)*

Register a set of demo asset sources containing example assets.
**Note**: These are demonstration assets not meant for production use.
Available demo asset sources:
- `'ly.img.image'` - Sample images
- `'ly.img.image.upload'` - Demo source to upload image assets
- `'ly.img.audio'` - Sample audios
- `'ly.img.audio.upload'` - Demo source to upload audio assets
- `'ly.img.video'` - Sample videos
- `'ly.img.video.upload'` - Demo source to upload video assets

```typescript
addDemoAssetSources({
    baseURL,
    excludeAssetSourceIds,
    sceneMode,
    withUploadAssetSources
  }?: {
    /**
     * The source of the demo asset definitions, must be absolute. Defaults to IMG.LY CDN.
     */
    baseURL?: string;

    /** A list of IDs, that will be ignored during load */
    excludeAssetSourceIds?: DemoAssetSourceId[];
    /**
     * @deprecated Since v1.72. Scene mode no longer affects which asset sources are loaded.
     */
    sceneMode?: SceneMode;

    /** If 'true' asset sources for uploads are added (default false) */
    withUploadAssetSources?: boolean;
  }): Promise<void>
```

**Parameters:**
- `options` - Configuration options for loading demo asset sources.

**Returns:** A promise that resolves when all demo asset sources are loaded.

---

For complete type definitions, see the [CE.SDK TypeScript API Reference](https://img.ly/docs/cesdk/engine/api/).