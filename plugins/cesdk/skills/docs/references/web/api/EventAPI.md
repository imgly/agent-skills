# EventAPI

## Event Subscriptions

Subscribe to block lifecycle events with filtering and callback management.

### subscribe()

Subscribe to block lifecycle events.
Events are bundled and delivered at the end of each engine update cycle for efficient processing.

```typescript
subscribe(blocks: DesignBlockId[],
    callback: (events: BlockEvent[]) => void): () => void
```

**Parameters:**
- `blocks` - List of blocks to filter events by. If empty, events for all blocks are sent.
- `callback` - Function called with bundled events.

**Returns:** A method to unsubscribe from the events.

### subscribeChanges()

Subscribe to the property-level changes of each engine update.
The engine sends one batch at the end of each update that changed anything the filter selects. A write and a
read in the same update see the new value, before the batch arrives.
```javascript
const unsubscribe = engine.event.subscribeChanges(
  { blocks: [block], keys: ['opacity'] },
  (batch) => {
    for (const update of batch.updated) {
      console.log(update.block, update.values);
    }
  }
);
```

```typescript
subscribeChanges(filter: BlockChangeFilter,
    callback: (batch: ChangeBatch) => void): () => void
```

**Parameters:**
- `filter` - Selects the kinds, blocks, keys and channels to receive.
- `callback` - Receives each batch.

**Returns:** A function that ends the subscription.

---

For complete type definitions, see the [CE.SDK TypeScript API Reference](https://img.ly/docs/cesdk/engine/api/).