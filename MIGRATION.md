# Migration notes for the examples

Changes made to the examples when they moved to a new viewer version. Use them as a guide when you update your own code.

## Viewer 3.24

Checked with `3.24.0-dev.297` on staging (all 162 examples loaded and compared with production).

### Outputs with sdTF have no `content_array` node any more (SS-10791)

The tree of an output that loads sdTF (`loadSdtf: true`) is the same as without sdTF: `output/transformation/<glTF scene>/...`. `output.node.children[0]` is now the `transformation` node, not the merged content.

Look nodes up by name instead of stepping in by index:

```ts
// before
const contentArrayNode = outputNode.children[0];
const chunkNode = contentArrayNode.children.find((c) => c.name === "ab7cd2ee-...")!;

// after
const chunkNode = outputNode.getNodesByName("ab7cd2ee-...")[0];
```

The sdTF item data is now added to the glTF node it belongs to, next to the geometry data. Do not expect it at `data[0]`; look for it by type:

```ts
// before
const itemData = <SDTFItemData>node.children[0].data[0];

// after
const itemData = <SDTFItemData>node.children[0].data.find((d) => d instanceof SDTFItemData);
```

Changed in `examples/attribute_visualization/clickable` (SS-10812).

### A computation keeps unchanged outputs and their nodes (SS-10633)

After a computation, the viewer keeps the nodes of outputs that did not change. A node that was hidden with `updateVersion(false, false)` therefore stays in the scene with its old version, and the viewer does not see the change.

Give the node a full new version:

```ts
// before
node.visible = false;
node.updateVersion(false, false);

// after
node.visible = false;
node.updateVersion();
```

Changed in `examples/showcase/kitchen_interaction` (SS-10850).

### Settings version 7.2

`viewport/settings` fails with "Session.applySettings: Was not able to validate config object" with `3.24.0-dev.297`. The viewer writes settings version 7.2, but the published `@shapediver/viewer.settings` (1.3.3) only knows 7.1. This is a viewer bug (SS-10882), not a change you need to make; the example works again once a fixed `@shapediver/viewer.settings` is published.

### Other changes you may notice

- Gem materials look different (SS-10703): `materials/gem_material/*`.
- Lines and points no longer cast shadows by default (SS-10683).
- Camera setters no longer send `VIEWPORT_UPDATED` (SS-10551, SS-10554).
- While you drag with a button held, hover highlights stop until you let go (SS-10800).
- `viewport.getEffect` can return `undefined` (SS-10612).

None of the examples needed a code change for these.
