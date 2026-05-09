## 1. Issue

**Issue link:** https://github.com/excalidraw/excalidraw/issues/11120

**PR:** [#11127 — feat: add "Purge deleted items" menu action](https://github.com/excalidraw/excalidraw/pull/11127)

**Branch:** [feat/purge-deleted-elements](https://github.com/gpedralho/excalidraw/tree/feat/purge-deleted-elements)


**Description:**
Excalidraw never physically removes elements when the user deletes them. Instead, elements are kept in the scene file with the flag `isDeleted: true`, which is necessary to support undo/redo and live collaboration synchronisation. Over time, as users repeatedly create and delete elements, these soft-deleted entries accumulate in the file, causing it to grow significantly.

A user reported that their save files had grown beyond 5 MB, with no built-in way to clean them up short of manually editing the raw JSON or starting from scratch. The application provided no mechanism to permanently remove these ghost elements.

**Impact without the fix:**

- Save files grow unboundedly even when the visible canvas is nearly empty.
- Load and save performance degrades as the application must process the full element array, including deleted entries.
- No user-facing solution existed prior to this fix.

---

## 2. Requirements

### Platform

Excalidraw is a web application that runs in the browser. It is also available as a React component library (`packages/excalidraw`) that can be embedded in any web product. The fix is applied exclusively to the `excalidraw-app` layer (the hosted web product at excalidraw.com) for the menu entry, and to `packages/excalidraw` for the action logic.

### Feature Description

A new menu action — **Purge deleted items** — must be added to the application's main menu. The feature must:

- Be accessible from the main (hamburger) menu, grouped near the existing **Clear canvas** action.
- Display a tooltip on hover explaining its purpose: removing soft-deleted elements to reduce file size.
- Show a confirmation dialog before executing, warning the user that the operation is irreversible and will clear the undo/redo history.
- Be **hidden** when the user is in a live collaboration session, as purging in that context could cause state inconsistencies for other participants.
- Permanently remove all elements with `isDeleted: true` from the scene element array.
- Clear the undo/redo history upon execution (`CaptureUpdateAction.NEVER`).
- Have all user-facing strings internationalised (i18n), with English strings provided as the source locale.

### User Story

> As a user with a large Excalidraw file that has accumulated deleted elements, I want to purge those hidden elements so that my file size is reduced and performance is improved, without having to manually edit the JSON or start from scratch.

---

## 3. Source Code Files

### 3.1 Modified Files

| File | Role |
|------|------|
| `packages/excalidraw/actions/actionCanvas.tsx` | Defines the new `actionPurgeDeletedElements` action: filters soft-deleted elements and clears selection with `CaptureUpdateAction.NEVER` |
| `packages/excalidraw/actions/types.ts` | Extends the `ActionName` union type with `"purgeDeletedElements"` |
| `packages/excalidraw/actions/index.ts` | Re-exports `actionPurgeDeletedElements` so it is available to other modules |
| `packages/excalidraw/components/ActiveConfirmDialog.tsx` | Extends the `activeConfirmDialogAtom` type and adds the new confirmation dialog case |
| `excalidraw-app/components/AppMainMenu.tsx` | Adds the menu item with trash icon, tooltip, conditional visibility (hidden during collab), and dialog trigger |
| `packages/excalidraw/locales/en.json` | Adds English i18n keys for the menu label, tooltip, and all confirmation dialog strings |

### 3.2 Key Code Fragments

**Core action — filter and clear history:**
```ts
export const actionPurgeDeletedElements = register({
  name: "purgeDeletedElements",
  label: "buttons.purgeDeletedItems",
  perform: (elements, appState) => {
    return {
      elements: elements.filter((el) => !el.isDeleted),
      appState: { ...appState, selectedElementIds: {}, selectedGroupIds: {} },
      captureUpdate: CaptureUpdateAction.NEVER,
    };
  },
});
```

**Menu item — hidden during collaboration:**
```tsx
{!props.isCollaborating && (
  <MainMenu.Item
    icon={TrashIcon}
    className="highlighted"
    title={t("labels.purgeDeletedItemsTooltip")}
    onSelect={() => setActiveConfirmDialog("purgeDeletedElements")}
  >
    {t("buttons.purgeDeletedItems")}
  </MainMenu.Item>
)}
```

**Confirmation dialog — new case in `ActiveConfirmDialog`:**
```tsx
if (activeConfirmDialog === "purgeDeletedElements") {
  return (
    <ConfirmDialog
      onConfirm={() => {
        actionManager.executeAction(actionPurgeDeletedElements);
        setActiveConfirmDialog(null);
      }}
      onCancel={() => setActiveConfirmDialog(null)}
      title={t("purgeDeletedItemsDialog.title")}
      confirmText={t("purgeDeletedItemsDialog.confirm")}
    >
      <p>{t("purgeDeletedItemsDialog.description")}</p>
    </ConfirmDialog>
  );
}
```

**i18n keys (`en.json`):**
```json
"purgeDeletedItemsTooltip": "Removes elements marked as deleted to reduce file size",
"purgeDeletedItems": "Purge deleted items",
"purgeDeletedItemsDialog": {
  "title": "Purge deleted items",
  "description": "This will permanently remove all deleted elements from the file. This action cannot be undone: your undo/redo history will be cleared.",
  "confirm": "Purge"
}
```

---

## 4. Design of the Fix

Three UML diagrams were produced to document the design of the solution. The feature touches three distinct layers: user interaction (menu), application state (dialog atom), and scene data (action). Each diagram documents a different aspect of this flow.

### 4.1 Use Case Diagram

```mermaid
graph TD
    User(["👤 User"])

    subgraph System["Excalidraw Web App"]
        UC1("Delete Element")
        UC2("Purge Deleted Items")
        UC3("Confirm Purge Dialog")
        UC4("Clear Canvas")
    end

    Collab["Note: hidden during\nlive collaboration"]

    User --> UC1
    User --> UC2
    User --> UC4

    UC2 -. "<<include>>" .-> UC3
    UC1 -. "<<precondition>>" .-> UC2
    UC2 -. "<<constraint>>" .-> Collab
```

The use case diagram shows the feature in context. The new use case is **Purge Deleted Items**. The `<<include>>` relationship to the confirmation dialog reflects the mandatory confirmation step — the action cannot be triggered without it. The `<<precondition>>` from **Delete Element** to **Purge Deleted Items** reflects the conceptual dependency: purge is only meaningful because deleted elements are retained with `isDeleted: true` rather than removed immediately. The constraint note documents the collaboration guard: the menu item is hidden during active collaboration sessions to prevent state inconsistencies.

### 4.2 State Diagram

```mermaid
stateDiagram-v2
    [*] --> Active : User creates element

    Active --> SoftDeleted : User deletes element\n(isDeleted = true)
    SoftDeleted --> Active : User undoes deletion\n(undo/redo history)

    SoftDeleted --> Removed : User confirms\n"Purge deleted items"

    Removed --> [*]

    note right of Removed
        Undo/redo history is cleared.
        Element cannot be recovered.
    end note

    note right of SoftDeleted
        Element remains in scene array.\nInvisible on canvas but\npresent in saved file.
    end note
```

The state diagram models the full lifecycle of an Excalidraw element from creation to permanent removal. Three states exist: **Active** (visible on canvas), **SoftDeleted** (invisible but present in the scene array with `isDeleted: true`), and **Removed** (permanently absent from the array). The transition from **SoftDeleted** back to **Active** via undo is the reason the soft-delete mechanism exists in the first place. The new **Removed** state introduced by this feature is terminal — once the purge is executed, `CaptureUpdateAction.NEVER` ensures no undo entry is recorded, making the operation irreversible.

---

## 5. Fix Source Code

### 5.1 `packages/excalidraw/actions/actionCanvas.tsx` — New Action

```diff
+export const actionPurgeDeletedElements = register({
+  name: "purgeDeletedElements",
+  label: "buttons.purgeDeletedItems",
+  trackEvent: { category: "canvas" },
+  perform: (elements, appState) => {
+    return {
+      elements: elements.filter((element) => !element.isDeleted),
+      appState: {
+        ...appState,
+        selectedElementIds: {},
+        selectedGroupIds: {},
+      },
+      captureUpdate: CaptureUpdateAction.NEVER,
+    };
+  },
+});
```

When the user confirms the purge, this action goes through the list of all elements and keeps only the ones that are not marked as deleted. It also clears the current selection so nothing is left in an inconsistent state. The `CaptureUpdateAction.NEVER` flag tells the app not to save this operation to the undo/redo history — which is exactly what was warned to the user in the dialog. This is the only place in the codebase that permanently removes elements; all other deletion paths only set `isDeleted: true`.

### 5.2 `packages/excalidraw/actions/types.ts` — ActionName Extension

```diff
   | "toggleLassoTool"
   | "toggleShapeSwitch"
-  | "togglePolygon";
+  | "togglePolygon"
+  | "purgeDeletedElements";
```

The `ActionName` union type is the TypeScript contract for all registered actions in Excalidraw. Adding `"purgeDeletedElements"` here ensures that any code that references an action by name — such as the action manager's `executeAction` method or keyboard binding system — is checked at compile time. Without this change, the TypeScript compiler would reject calls to `executeAction(actionPurgeDeletedElements)`.

### 5.3 `packages/excalidraw/actions/index.ts` — Export

```diff
   actionResetZoom,
   actionZoomToFit,
   actionToggleTheme,
+  actionPurgeDeletedElements,
 } from "./actionCanvas";
```

This single-line change makes `actionPurgeDeletedElements` part of the package's public exports. `ActiveConfirmDialog.tsx` imports it from this index file, following the project's convention of routing all action imports through the barrel export rather than importing directly from the implementation file.

### 5.4 `packages/excalidraw/components/ActiveConfirmDialog.tsx` — New Dialog Case

```diff
-export const activeConfirmDialogAtom = atom<"clearCanvas" | null>(null);
+export const activeConfirmDialogAtom = atom<"clearCanvas" | "purgeDeletedElements" | null>(null);
```

```diff
+  if (activeConfirmDialog === "purgeDeletedElements") {
+    return (
+      <ConfirmDialog
+        onConfirm={() => {
+          actionManager.executeAction(actionPurgeDeletedElements);
+          setActiveConfirmDialog(null);
+        }}
+        onCancel={() => setActiveConfirmDialog(null)}
+        title={t("purgeDeletedItemsDialog.title")}
+        confirmText={t("purgeDeletedItemsDialog.confirm")}
+      >
+        <p>{t("purgeDeletedItemsDialog.description")}</p>
+      </ConfirmDialog>
+    );
+  }
```

`ActiveConfirmDialog` is a component that already handles the "Clear canvas" confirmation dialog using the same atom-based pattern. This change extends the atom's discriminated union with the new `"purgeDeletedElements"` variant, then adds the corresponding render branch. When the user clicks "Purge", `actionManager.executeAction` is called with the registered action — the dialog itself contains no scene-mutation logic. All text comes from the `t()` translation function, so the feature is immediately translatable.

### 5.5 `excalidraw-app/components/AppMainMenu.tsx` — Menu Item

```diff
+import { TrashIcon } from "@excalidraw/excalidraw/components/icons";
+import { useI18n } from "@excalidraw/excalidraw/i18n";
+import { activeConfirmDialogAtom } from "@excalidraw/excalidraw/components/ActiveConfirmDialog";
+import { useSetAtom } from "@excalidraw/excalidraw/editor-jotai";

+  const { t } = useI18n();
+  const setActiveConfirmDialog = useSetAtom(activeConfirmDialogAtom);

+  {!props.isCollaborating && (
+    <MainMenu.Item
+      icon={TrashIcon}
+      className="highlighted"
+      title={t("labels.purgeDeletedItemsTooltip")}
+      onSelect={() => setActiveConfirmDialog("purgeDeletedElements")}
+    >
+      {t("buttons.purgeDeletedItems")}
+    </MainMenu.Item>
+  )}
```

The menu item is placed immediately after the existing **Clear canvas** item, which is the natural grouping for destructive canvas operations. The `!props.isCollaborating` guard ensures it is completely absent from the DOM — not just disabled — during live collaboration sessions. Clicking the item writes `"purgeDeletedElements"` to the Jotai atom; the actual dialog rendering is handled entirely by `ActiveConfirmDialog`, which is already mounted in `App.tsx`. The `highlighted` class applies the same blue visual treatment used for other important menu actions.

### 5.6 `packages/excalidraw/locales/en.json` — i18n Keys

```diff
+    "purgeDeletedItemsTooltip": "Removes elements marked as deleted to reduce file size",

+    "purgeDeletedItems": "Purge deleted items",

+  "purgeDeletedItemsDialog": {
+    "title": "Purge deleted items",
+    "description": "This will permanently remove all deleted elements from the file. This action cannot be undone: your undo/redo history will be cleared.",
+    "confirm": "Purge"
+  },
```

This file holds all English text used in the new feature: the menu item label (`buttons.purgeDeletedItems`), the tooltip shown on hover (`labels.purgeDeletedItemsTooltip`), and the three strings inside the confirmation dialog — title, warning message, and button label. Keeping all text in the locale file rather than hardcoding strings in components makes it straightforward to translate the feature into other languages in a follow-up PR.

---

## 6. Submit the Fix

### 6.1 Pull Request Metadata

| Field | Value |
|-------|-------|
| **PR number** | #11127 |
| **Title** | feat: add "Purge deleted items" menu action |
| **Branch** | `gpedralho:feat/purge-deleted-elements` → `excalidraw:master` |
| **Commits** | 2 (`feat: add "Purge deleted items" menu item`, `i18n: add localization keys for purge deleted items feature`) |
| **Files changed** | 6 |
| **Lines added** | +64 |
| **Lines removed** | -3 |
| **Status** | Open / Under Review |
| **PR URL** | https://github.com/excalidraw/excalidraw/pull/11127 |