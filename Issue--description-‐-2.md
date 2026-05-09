## 1. Issue

**Issue link:** https://github.com/excalidraw/excalidraw/issues/10660

**Branch:** [feat/limit-canva](https://github.com/gpedralho/excalidraw/tree/feat/limit-canva)

**PR:** [[Feature] Implement Bounded Canvas Constraints](https://github.com/excalidraw/excalidraw/pull/11159)

**Description:**
A user reported that Excalidraw's canvas is infinite by design, but certain use cases require a bounded, finite canvas — for instance, constraining a whiteboard to a fixed-size area (e.g., a specific slide, a form, or a bounded workspace). The issue asked whether a canvas size limit was possible, either as a built-in option or a library prop exposed to integrators.

**Impact without the fix:**
Without this feature, Excalidraw embedders have no mechanism to prevent users from panning outside a defined region, drawing elements beyond the intended area, or zooming out to see an unbounded canvas. This makes Excalidraw unsuitable for use cases that require a contained, page-like drawing surface — such as digital form builders, bounded whiteboards, slide editors, or kiosk-style applications.


---

## 2. Requirements

**Platform:** Web application (browser-based React component library, usable as a standalone app at excalidraw.com or embedded via the `@excalidraw/excalidraw` npm package)

**Feature description:**
The feature must expose a new optional prop `canvasLimit` on the `<Excalidraw>` component. This prop accepts an object with four optional numeric fields — `minX`, `maxX`, `minY`, `maxY` — that define the rectangular boundary of the canvas in scene coordinates. When set:

- The user cannot pan or scroll the viewport outside the defined area.
- Existing elements cannot be dragged beyond the boundary.
- Newly drawn elements are clipped to the boundary as they are being created.
- The zoom level is automatically floored to the minimum value that keeps the boundary fully visible, preventing the user from zooming out further.
- Zoom controls (zoom in/out buttons) are hidden, since the zoom level is now partially managed by the constraint system.

**User story:**
> As an application developer embedding Excalidraw in my product, I want to constrain the drawing area to a specific rectangular region so that users cannot pan or draw outside a defined canvas boundary, making Excalidraw suitable for fixed-size, page-like use cases.

---

## 3. Source Code Files

### 3.1 Modified Files

| File | Role |
|------|------|
| `packages/excalidraw/types.ts` | Adds the `canvasLimit` prop type definition to the public `ExcalidrawProps` interface |
| `packages/excalidraw/index.tsx` | Passes `canvasLimit` from the public API into the internal `App` component |
| `packages/excalidraw/components/App.tsx` | Core of the implementation: adds `getClampedScroll()` method and integrates boundary enforcement into scroll, pan, zoom, and drag logic |
| `packages/excalidraw/components/LayerUI.tsx` | Receives and forwards `canvasLimit` down to the `Footer` component |
| `packages/excalidraw/components/footer/Footer.tsx` | Conditionally hides the zoom controls when `canvasLimit` is active |
| `packages/element/src/dragElements.ts` | Enforces the boundary when dragging selected elements and when drawing new elements |
| `excalidraw-app/App.tsx` | Activates the feature in the reference application with a concrete example boundary |

### 3.2 Key Code Fragments

**Type definition (`types.ts`):**

```ts
canvasLimit?: {
  minX?: number;
  minY?: number;
  maxX?: number;
  maxY?: number;
};
```

**Scroll clamping logic (`App.tsx` — `getClampedScroll`):**

```ts
if (minX !== -Infinity && maxX !== Infinity && maxX > minX) {
  newZoom = Math.max(newZoom, width / (maxX - minX));
}
if (canvasLimit.minX !== undefined) {
  newScrollX = Math.min(newScrollX, -canvasLimit.minX);
}
if (canvasLimit.maxX !== undefined) {
  newScrollX = Math.max(newScrollX, (width / newZoom) - canvasLimit.maxX);
}
```

**Drag clamping logic (`dragElements.ts` — `dragSelectedElements`):**

```ts
if (minX + adjustedOffset.x < defaultMinX) {
  adjustedOffset.x = defaultMinX - minX;
}
if (maxX + adjustedOffset.x > defaultMaxX) {
  adjustedOffset.x = defaultMaxX - maxX;
}
```

**New element clip logic (`dragElements.ts` — `dragNewElement`):**

```ts
if (newX < defaultMinX) {
  width -= (defaultMinX - newX);
  newX = defaultMinX;
}
if (newX + width > defaultMaxX) {
  width = defaultMaxX - newX;
}
```

**Zoom control hiding (`Footer.tsx`):**

```tsx
{!canvasLimit && (
  <ZoomActions
    renderAction={actionManager.renderAction}
    zoom={appState.zoom}
  />
)}
```

---

## 4. Design of the Fix

The fix was designed by identifying the three independent subsystems where boundary enforcement is required: the **viewport** (scroll and zoom), **element dragging**, and **element creation**. Each was addressed separately but all are driven by the same `canvasLimit` prop.

### 4.1 Use Case Diagram

```mermaid
graph TD
    Integrator(["👤 Excalidraw Integrator"])
    User(["👤 End User"])

    subgraph System["Excalidraw System"]
        UC1("Configure canvasLimit Prop")
        UC2("Pan Canvas")
        UC3("Zoom In/Out")
        UC4("Drag Existing Element")
        UC5("Draw New Element")
        UC6("Enforce Canvas Boundary")
    end

    Integrator --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5

    UC1 -. "<<precondition>>" .-> UC6
    UC2 -. "<<extend>>" .-> UC6
    UC3 -. "<<extend>>" .-> UC6
    UC4 -. "<<extend>>" .-> UC6
    UC5 -. "<<extend>>" .-> UC6
```

The use case diagram shows the primary actor — the **Excalidraw Integrator** — who configures `canvasLimit` at initialization time, and the **End User** who interacts with the canvas at runtime. The use cases on the End User side include: *Pan Canvas*, *Zoom In/Out*, *Drag Existing Element*, and *Draw New Element*. The system boundary wraps all four use cases, and each is connected to the `<<extend>>` use case *Enforce Canvas Boundary*, which is triggered automatically whenever the action would exceed the defined limits. The Integrator's use case is *Configure canvasLimit Prop*, which is a precondition for boundary enforcement to be active.

### 4.2 Class / Component Diagram

```mermaid
classDiagram
    class ExcalidrawProps {
        +canvasLimit?: CanvasLimit
        +onChange?
        +viewModeEnabled?
        +zenModeEnabled?
    }

    class CanvasLimit {
        +minX?: number
        +maxX?: number
        +minY?: number
        +maxY?: number
    }

    class ExcalidrawBase {
        +props: ExcalidrawProps
        +render() JSX
    }

    class App {
        +props: AppProps
        -getClampedScroll(scrollX, scrollY, zoom, w, h) ClampedState
        -translateCanvas(state, callback) void
        +render() JSX
    }

    class LayerUI {
        +canvasLimit?: CanvasLimit
        +render() JSX
    }

    class Footer {
        +canvasLimit?: CanvasLimit
        +render() JSX
    }

    class dragElements {
        <<module>>
        +dragSelectedElements(elements, offset, snap, grid, canvasLimit?)
        +dragNewElement(params, canvasLimit?)
    }

    ExcalidrawProps --> CanvasLimit : contains
    ExcalidrawBase ..> ExcalidrawProps : reads canvasLimit
    ExcalidrawBase --> App : renders, forwards canvasLimit
    App --> LayerUI : passes canvasLimit
    LayerUI --> Footer : passes canvasLimit
    App ..> dragElements : calls with canvasLimit
    App --> App : getClampedScroll() called\nby translateCanvas()
```

The component diagram shows the prop-threading chain: `ExcalidrawProps` (defined in `types.ts`) declares `canvasLimit`. The `ExcalidrawBase` component in `index.tsx` reads it and forwards it to `App`. `App` passes it to `LayerUI`, which passes it to `Footer`. Separately, `App` also passes `canvasLimit` directly to calls in `dragElements.ts` (both `dragSelectedElements` and `dragNewElement`). The `getClampedScroll` private method lives in `App` and is called from two places: the existing `scrollCanvas` method and the updated `translateCanvas` method.

---

## 5. Fix Source Code

### 5.1 `packages/excalidraw/types.ts` — New Prop Declaration

```diff
+  /**
+   * Constrains the canvas view and panning within the specified boundaries.
+   */
+  canvasLimit?: {
+    minX?: number;
+    minY?: number;
+    maxX?: number;
+    maxY?: number;
+  };
   viewModeEnabled?: boolean;
```

This is the entry point of the entire feature from the library consumer's perspective. By adding `canvasLimit` to `ExcalidrawProps`, the prop becomes part of the public API contract of the `@excalidraw/excalidraw` package. All four boundary fields are optional, which means integrators can define only the axes they care about — for example, a `maxX` and `maxY` alone would cap the bottom-right corner while leaving the top-left unbounded. The TypeScript type system ensures that consumers cannot pass invalid shapes to the prop.

### 5.2 `packages/excalidraw/index.tsx` — Prop Thread-Through

```diff
           aiEnabled={aiEnabled !== false}
           showDeprecatedFonts={showDeprecatedFonts}
           renderScrollbars={renderScrollbars}
+          canvasLimit={props.canvasLimit}
         >
```

`index.tsx` is the public entry point of the library. It wraps the internal `App` class component with some initialization logic. This single-line change connects the externally declared prop to the internal implementation. Without this line, the prop would be accepted by TypeScript but never reach the component tree.

### 5.3 `packages/excalidraw/components/App.tsx` — Core Boundary Enforcement

#### 5.3.1 `getClampedScroll` — New Private Method

```diff
+  private getClampedScroll = (
+    scrollX: number,
+    scrollY: number,
+    zoomValue: number,
+    width: number,
+    height: number
+  ) => {
+    let newScrollX = scrollX;
+    let newScrollY = scrollY;
+    let newZoom = zoomValue;
+    const canvasLimit = this.props.canvasLimit;
+
+    if (canvasLimit) {
+      const minX = canvasLimit.minX ?? -Infinity;
+      const maxX = canvasLimit.maxX ?? Infinity;
+      const minY = canvasLimit.minY ?? -Infinity;
+      const maxY = canvasLimit.maxY ?? Infinity;
+
+      if (minX !== -Infinity && maxX !== Infinity && maxX > minX) {
+        newZoom = Math.max(newZoom, width / (maxX - minX));
+      }
+      if (minY !== -Infinity && maxY !== Infinity && maxY > minY) {
+        newZoom = Math.max(newZoom, height / (maxY - minY));
+      }
+
+      if (canvasLimit.minX !== undefined) {
+        newScrollX = Math.min(newScrollX, -canvasLimit.minX);
+      }
+      if (canvasLimit.maxX !== undefined) {
+        newScrollX = Math.max(newScrollX, (width / newZoom) - canvasLimit.maxX);
+      }
+      if (canvasLimit.minY !== undefined) {
+        newScrollY = Math.min(newScrollY, -canvasLimit.minY);
+      }
+      if (canvasLimit.maxY !== undefined) {
+        newScrollY = Math.max(newScrollY, (height / newZoom) - canvasLimit.maxY);
+      }
+    }
+
+    return {
+      scrollX: newScrollX,
+      scrollY: newScrollY,
+      ...(newZoom !== zoomValue ? { zoom: { value: newZoom as any } } : {})
+    };
+  };
```

This is the heart of the viewport constraint logic. It operates in Excalidraw's coordinate system, where `scrollX`/`scrollY` are offsets in scene units and zoom is a multiplier applied to the entire scene. The method first enforces a **minimum zoom**: if the canvas is bounded in both X or Y, the viewport must be zoomed in enough to show the entire boundary width (or height) within the screen. This prevents the user from zooming out and seeing grey space beyond the limit. Then it enforces **scroll clamping**: for each defined boundary edge, the scroll offset is constrained so the viewport cannot move past it. The coordinate math (`-canvasLimit.minX` and `(width / newZoom) - canvasLimit.maxX`) arises from how Excalidraw converts between screen pixels and scene coordinates.

#### 5.3.2 Integration into `translateCanvas`

```diff
   private translateCanvas: React.Component<any, AppState>["setState"] = (
     state,
+    callback,
   ) => {
     this.cancelInProgressAnimation?.();
     this.maybeUnfollowRemoteUser();
-    this.setState(state);
+
+    if (typeof state === "function") {
+      this.setState((prevState, props) => {
+        const nextState = state(prevState, props) as Partial<AppState> | null;
+        if (!nextState) { return null; }
+        const scrollX = nextState.scrollX ?? prevState.scrollX;
+        const scrollY = nextState.scrollY ?? prevState.scrollY;
+        const zoom = nextState.zoom ?? prevState.zoom;
+        const clamped = this.getClampedScroll(scrollX, scrollY, zoom.value, prevState.width, Math.max(prevState.height, 1));
+        return { ...nextState, ...clamped } as Pick<AppState, keyof AppState>;
+      }, callback);
+    } else {
+      const nextState = state as Partial<AppState> | null;
+      const scrollX = nextState?.scrollX ?? this.state.scrollX;
+      const scrollY = nextState?.scrollY ?? this.state.scrollY;
+      const zoom = nextState?.zoom ?? this.state.zoom;
+      const clamped = this.getClampedScroll(scrollX, scrollY, zoom.value, this.state.width, Math.max(this.state.height, 1));
+      this.setState({ ...(state as any), ...clamped } as Pick<AppState, keyof AppState>, callback);
+    }
   };
```

`translateCanvas` is the central method used by all user-driven viewport changes (panning, pinch-zoom, keyboard navigation). Previously it was a thin wrapper around `setState`. This change intercepts every viewport state update — whether `state` is a plain object or a functional updater — and runs `getClampedScroll` before the state is committed. The result is that **no matter where the scroll or zoom originates**, it is always clamped before reaching the canvas. The two branches (function vs. object) handle React's two `setState` call signatures.

### 5.4 `packages/element/src/dragElements.ts` — Drag and Draw Constraints

#### 5.4.1 Dragging Selected Elements

```diff
 export const dragSelectedElements = (
   ...
   gridSize: NullableGridSize,
+  canvasLimit?: { minX?: number; minY?: number; maxX?: number; maxY?: number }
 ) => {
   ...
-  const adjustedOffset = calculateOffset(...);
+  let adjustedOffset = calculateOffset(...);

+  if (canvasLimit) {
+    const [minX, minY, maxX, maxY] = getCommonBounds(origElements);
+    if (minX + adjustedOffset.x < defaultMinX) {
+      adjustedOffset.x = defaultMinX - minX;
+    }
+    if (maxX + adjustedOffset.x > defaultMaxX) {
+      adjustedOffset.x = defaultMaxX - maxX;
+    }
+    if (minY + adjustedOffset.y < defaultMinY) {
+      adjustedOffset.y = defaultMinY - minY;
+    }
+    if (maxY + adjustedOffset.y > defaultMaxY) {
+      adjustedOffset.y = defaultMaxY - maxY;
+    }
+  }
```

`getCommonBounds` returns the bounding box `[minX, minY, maxX, maxY]` of all selected elements in their **current** position (before the drag offset is applied). By comparing the post-offset bounding box against the canvas limits and clamping the offset, this ensures that the group of elements slides up to the boundary but cannot cross it. The clamping is applied to `adjustedOffset` (not to the element positions directly), so grid snapping and other offset adjustments computed earlier are preserved as much as possible.

#### 5.4.2 Drawing New Elements

```diff
+  if (canvasLimit) {
+    if (newX < defaultMinX) {
+      width -= (defaultMinX - newX);
+      newX = defaultMinX;
+    }
+    if (newX + width > defaultMaxX) {
+      width = defaultMaxX - newX;
+    }
+    if (newY < defaultMinY) {
+      height -= (defaultMinY - newY);
+      newY = defaultMinY;
+    }
+    if (newY + height > defaultMaxY) {
+      height = defaultMaxY - newY;
+    }
+  }
```

When a user draws a new shape, `dragNewElement` is called on every pointer move to update the element's position and dimensions. If the user starts drawing outside the boundary (or drags into it), this block clips the origin (`newX`/`newY`) to the boundary edge and simultaneously reduces the width or height to compensate — otherwise the element would shrink in the wrong direction. This creates a natural "clipping" experience: the element grows until it hits the wall and then simply stops extending beyond it.

### 5.5 `packages/excalidraw/components/footer/Footer.tsx` — Hide Zoom Controls

```diff
-            <ZoomActions
-              renderAction={actionManager.renderAction}
-              zoom={appState.zoom}
-            />
+            {!canvasLimit && (
+              <ZoomActions
+                renderAction={actionManager.renderAction}
+                zoom={appState.zoom}
+              />
+            )}
```

When `canvasLimit` is active, the zoom level is partially under the control of the constraint system (it is floored to a minimum that keeps the boundary visible). Showing zoom-out and zoom-in buttons while the system overrides the zoom would create a confusing UX — the user could press zoom-out and see no change. The simplest correct solution is to hide the zoom controls entirely when a canvas limit is in effect. The `canvasLimit` prop is passed down through `LayerUI` → `Footer` for this purpose.

### 5.6 `excalidraw-app/App.tsx` — Reference App Demo

```diff
       <Excalidraw
+        canvasLimit={{ minX: 0, maxX: 2000, minY: 0, maxY: 1000 }}
         onChange={onChange}
```

This activates the feature in the official Excalidraw web application with a concrete boundary of 2000×1000 scene units, starting at the origin. This serves both as a demonstration that the API works end-to-end and as a visual regression test surface during development. In a production deployment, this prop would be removed or made configurable per use case.

---

## 6. Submit the Fix

| Field | Value |
|-------|-------|
| **PR number** | #11159 |
| **Title** | [Feature] Implement Bounded Canvas Constraints |
| **Branch** | `gpedralho:feat/limit-canva` → `excalidraw:master` |
| **Commits** | 1 (`feat: Add a size limit to canva`) |
| **Files changed** | 7 |
| **Lines added** | +148 |
| **Lines removed** | -7 |
| **Status** | Open / Under Review |
| **PR URL** | https://github.com/excalidraw/excalidraw/pull/11159 |