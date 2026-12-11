---
uid: DataMiner_Apps_Frame_Style
description: "Style the frame around a DataMiner app and learn how to expand it over the DataMiner header bar and restore the layout."
---

# Styling the app frame

From DataMiner web apps 10.6.0 [CU11] (Main Release) and 10.7.2 (Feature Release), your app can style the frame that DataMiner renders around it. These styles apply to the host's frame container, not to the page inside the iframe.

## Message syntax

Send a `frameStyle` message to `window.parent` with either `set` or `update`.

```typescript
type FrameStyles = Record<string, string | number | null>;
type FrameStyleMessage = {
    frameStyle:
        | { set: FrameStyles; update?: never }
        | { update: FrameStyles; set?: never };
};
```

`set` replaces all styles previously supplied by the app. An empty `set` clears them. `update` changes only the named properties. Use `null` to remove a property. Property names cannot be blank, and numeric values must be finite.

## Covering and revealing the header bar

To give your app more room, expand its frame over the DataMiner header bar. This covers the header bar without removing it. Provide a control inside your app to reveal the header bar again, since its controls are not accessible while the frame covers it.

The example uses `49px` to match the host's offset below the header bar. Adjust the value if your layout uses a different offset.

```javascript
function coverHeaderBar() {
    window.parent.postMessage({
        frameStyle: {
            set: {
                "--top-shift": "49px",
                position: "absolute",
                inset: "calc(-1 * var(--top-shift)) 0 0",
                height: "calc(100% + var(--top-shift))",
                "z-index": 4,
                transition: "top 0.4s, height 0.4s"
            }
        }
    }, "*");
}

function revealHeaderBar() {
    window.parent.postMessage({
        frameStyle: { update: { "--top-shift": "0px" } }
    }, "*");
}
```

## Error messages

The host sends errors as `{ type: "error", message: string }` window messages. Successful commands do not send a reply.

| Message | Meaning |
| --- | --- |
| `Invalid frame style command.` | The message does not contain exactly one of `set` or `update`, or its style object has an invalid property name or value. |
