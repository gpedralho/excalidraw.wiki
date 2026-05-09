## 1. Issue

**Issue link:** https://github.com/excalidraw/excalidraw/issues/10975

**Branch:** [feat/git-integration](https://github.com/gpedralho/excalidraw/tree/feat/git-integration)

**PR:** [[Feature] GitHub Integration — Load and Save Excalidraw Files from GitHub Repositories](https://github.com/excalidraw/excalidraw/pull/11160)

**Description:**
Users of Excalidraw have no built-in way to persist their diagrams to a version-controlled location. When working on technical documentation, architecture diagrams, or any drawing that should live alongside source code, users must manually export a `.excalidraw` file and commit it themselves. There is no integrated workflow for loading an existing diagram from a repository or saving updates back to it.

**Impact without the fix:**
Without this feature, teams that store Excalidraw diagrams in Git repositories must rely on a fully manual export-save-commit cycle. There is no way to open a diagram directly from a GitHub repo, edit it, and commit the changes back without leaving the browser. This creates friction for any workflow where diagrams are treated as first-class project artifacts.

---

## 2. Requirements

**Platform:** Web application (excalidraw.com — the `excalidraw-app/` layer of the monorepo; does not affect the embeddable `@excalidraw/excalidraw` library package)

**Feature description:**
The feature adds a GitHub integration layer to the Excalidraw web app. It must allow users to:

- Authenticate using a GitHub Personal Access Token (PAT) with `repo` scope, stored in `localStorage`.
- **Load** an existing `.excalidraw` file from any accessible GitHub repository: select a repo, pick a branch, browse `.excalidraw` files, and open one directly into the canvas.
- **Save** the current canvas to a GitHub repository: select a repo, pick a branch, set the file path and commit message, and commit the JSON.
- **Quick-save** via `Ctrl+S` / `Cmd+S` once a file has been loaded or saved (bypasses the repo/branch selection steps).
- Create a new blank `.excalidraw` file in a repository directly from the load dialog.
- Access load from the **Main Menu** and the **Welcome Screen**; access save from the **Export** dialog.

**User story:**
> As a developer who stores architecture diagrams alongside my source code, I want to load and save Excalidraw files directly from and to my GitHub repositories, so that I can keep my diagrams version-controlled without leaving the Excalidraw interface.

## Screenshots
- Home screen with the option to load a file from GitHub
<img width="1509" height="680" alt="image" src="https://github.com/user-attachments/assets/7177ccb6-c680-45e9-a256-725e26fbd637" />

- Enter a personal access token to authenticate with GitHub
<img width="572" height="439" alt="image" src="https://github.com/user-attachments/assets/7721bb3c-8d67-454c-9fcb-8499d860ebb4" />

- Screen to select a GitHub repository
<img width="572" height="336" alt="image" src="https://github.com/user-attachments/assets/4ef64e3e-10c7-44ad-b32b-4155e04e9762" />

- Screen to select a branch from the repository
<img width="588" height="424" alt="image" src="https://github.com/user-attachments/assets/52b5acad-59ef-4f79-97c8-067d90910959" />

- Screen to select an existing `.excalidraw` file or create a new one
<img width="601" height="468" alt="image" src="https://github.com/user-attachments/assets/de5a31ae-39ec-4956-b8bf-ff9a1e08d91e" />

- Screen to save the file with a custom commit message
<img width="585" height="513" alt="image" src="https://github.com/user-attachments/assets/7a4bb401-32cf-44dd-bef1-693553e4e7b8" />

- Confirmation screen after the file has been successfully saved
<img width="575" height="292" alt="image" src="https://github.com/user-attachments/assets/3d4f705b-fbf3-4f95-915d-b0c4805a89e9" />

---

## 3. Source Code Files

### 3.1 Modified / Created Files

| File | Role |
|------|------|
| `excalidraw-app/data/GitHubManager.ts` | New service module: token/config persistence in `localStorage`, all GitHub REST API calls (validate token, list repos/branches/files, read file content, commit file) |
| `excalidraw-app/components/GitHubSaveDialog.tsx` | New multi-step save dialog (token → repo → commit → success); exports `GitHubIcon`, Jotai atoms for dialog state, and `activeGitHubConfigAtom` |
| `excalidraw-app/components/GitHubLoadDialog.tsx` | New multi-step load dialog (token → repo → file browser); supports file creation; pre-fills save dialog config after load |
| `excalidraw-app/components/GitHubDialog.scss` | New shared stylesheet for both dialogs (steps, fields, selects, file list, error messages) |
| `excalidraw-app/App.tsx` | Mounts both dialogs; adds `handleGitHubLoad` callback; registers `Ctrl+S` / `Cmd+S` keyboard shortcut for quick-save; adds GitHub card to the Export dialog |
| `excalidraw-app/components/AppMainMenu.tsx` | Adds "Load from GitHub" item to the main hamburger menu |
| `excalidraw-app/components/AppWelcomeScreen.tsx` | Adds "Load from GitHub" item to the welcome screen center menu |
| `packages/excalidraw/locales/en.json` | Adds 86 i18n strings under the `github.*` namespace for all dialog text |
| `packages/excalidraw/actions/actionExport.tsx` | Minor cleanup: removes unused `ToolIcon.scss` import |

### 3.2 Key Code Fragments

**GitHubManager — commit file (create or update):**
```ts
async commitFile(token, config, content, message) {
  const endpoint = `/repos/${owner}/${repo}/contents/${path}`;
  let sha: string | undefined;
  try {
    const existing = await ghFetch<{ sha: string }>(token, `${endpoint}?ref=${branch}`);
    sha = existing.sha; // required by GitHub API to update an existing file
  } catch { /* file doesn't exist yet — create it */ }

  const body = {
    message,
    content: btoa(unescape(encodeURIComponent(content))), // UTF-8 → base64
    branch,
    ...(sha ? { sha } : {}),
  };
  await ghFetch(token, endpoint, { method: "PUT", body: JSON.stringify(body) });
}
```

**App.tsx — Ctrl+S quick-save shortcut:**
```ts
useEffect(() => {
  const handleKeyDown = (e: KeyboardEvent) => {
    if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "s") {
      if (activeGitHubConfig) {
        e.preventDefault();
        e.stopPropagation();
        setGitHubSaveQuickMode(true);
        setGitHubSaveDialogOpen(true);
      }
    }
  };
  window.addEventListener("keydown", handleKeyDown, true); // capture phase
  return () => window.removeEventListener("keydown", handleKeyDown, true);
}, [activeGitHubConfig, setGitHubSaveQuickMode, setGitHubSaveDialogOpen]);
```

**GitHubSaveDialog — quick mode skip-to-commit:**
```ts
if (isQuickMode) {
  const hasToken = !!GitHubManager.getToken();
  const cfg = GitHubManager.getConfig();
  if (hasToken && cfg) {
    setStep("commit"); // skip token and repo steps
    setOwner(cfg.owner);
    setRepo(cfg.repo);
    setBranch(cfg.branch);
    setFilePath(cfg.path);
    setCommitMsg(buildCommitMessage(cfg.path));
    return;
  }
  setIsQuickMode(false); // fallback to full flow if no saved config
}
```

**GitHubLoadDialog — post-load config sync:**
```ts
const config = { owner, repo, branch, path: filePath };
GitHubManager.setConfig(config);   // persist to localStorage
setActiveConfig(config);           // update Jotai atom → enables Ctrl+S
onLoad({ json, config });
setIsOpen(false);
```

**i18n key additions (`en.json`):**
```json
"github": {
  "save": { "dialogTitle": "Save to GitHub", ... },
  "load": { "dialogTitle": "Load from GitHub", ... },
  "errors": { "invalidToken": "Invalid token. Please try again.", ... }
}
```

---

## 4. Design of the Fix

The feature is structured around three independent concerns: **data access** (`GitHubManager`), **UI dialogs** (`GitHubSaveDialog`, `GitHubLoadDialog`), and **app-level integration** (`App.tsx`, menu components). State shared across components uses Jotai atoms. Persistence of the GitHub token and last-used repo config is handled via `localStorage`.

### 4.1 Use Case Diagram

```mermaid
graph TD
    Integrator(["👤 Developer / User"])

    subgraph System["Excalidraw Web App"]
        UC1("Authenticate with GitHub Token")
        UC2("Load File from GitHub")
        UC3("Save File to GitHub")
        UC4("Quick Save via Ctrl+S")
        UC5("Browse Repository Files")
        UC6("Create New File in Repository")
        UC7("Disconnect GitHub Account")
    end

    Integrator --> UC1
    Integrator --> UC2
    Integrator --> UC3
    Integrator --> UC4
    Integrator --> UC7

    UC2 -. "<<include>>" .-> UC1
    UC3 -. "<<include>>" .-> UC1
    UC2 -. "<<include>>" .-> UC5
    UC2 -. "<<extend>>" .-> UC6
    UC4 -. "<<extend>>" .-> UC3
```

The use case diagram shows the single actor — the **Developer/User** — interacting with the system. Authentication is an `<<include>>` of both Load and Save, because a valid token is required before either can proceed. Browsing repository files is an `<<include>>` of Load (the file list is always shown during loading). Creating a new file is an `<<extend>>` of Load — it appears only when no `.excalidraw` files exist in the selected branch. Quick Save (`Ctrl+S`) is an `<<extend>>` of the Save use case — it bypasses the repo-selection step and is only available after a config has been established.

### 4.2 Sequence Diagram — Save to GitHub Flow

```mermaid
sequenceDiagram
    actor User
    participant App as App.tsx
    participant SD as GitHubSaveDialog
    participant GM as GitHubManager
    participant GH as GitHub REST API

    User->>App: clicks "Save to GitHub" in Export dialog
    App->>SD: sets gitHubSaveDialogOpenAtom = true
    SD->>SD: initialise step based on stored token

    alt no token stored
        SD-->>User: show token step
        User->>SD: enters PAT and clicks Connect
        SD->>GM: validateToken(token)
        GM->>GH: GET /user
        GH-->>GM: user login
        GM-->>SD: success
        SD->>GM: setToken(token)
        SD->>GM: listRepos(token)
        GM->>GH: GET /user/repos
        GH-->>GM: repo list
        GM-->>SD: repos
        SD-->>User: show repo step
    else token already stored
        SD->>GM: listRepos(token)
        GM->>GH: GET /user/repos
        GH-->>GM: repo list
        GM-->>SD: repos
        SD-->>User: show repo step
    end

    User->>SD: selects repo and branch, clicks Next
    SD-->>User: show commit step (file path + commit message)
    User->>SD: confirms and clicks Commit
    SD->>App: getSceneElements / getAppState / getFiles
    App-->>SD: scene data
    SD->>GM: commitFile(token, config, json, message)
    GM->>GH: GET /repos/.../contents/path (check if file exists)
    GH-->>GM: existing sha (or 404)
    GM->>GH: PUT /repos/.../contents/path (with sha if updating)
    GH-->>GM: success
    GM-->>SD: done
    SD-->>User: show success step with link to file
```

### 4.3 Sequence Diagram — Load from GitHub Flow

```mermaid
sequenceDiagram
    actor User
    participant Menu as AppMainMenu / WelcomeScreen
    participant LD as GitHubLoadDialog
    participant GM as GitHubManager
    participant GH as GitHub REST API
    participant App as App.tsx

    User->>Menu: clicks "Load from GitHub"
    Menu->>LD: sets gitHubLoadDialogOpenAtom = true
    LD->>LD: if token exists go to repo step, else token step

    User->>LD: selects repo and branch, clicks Browse files
    LD->>GM: listExcalidrawFiles(token, owner, repo, branch)
    GM->>GH: GET /repos/.../branches/branch (resolve tree SHA)
    GH-->>GM: branch data with tree SHA
    GM->>GH: GET /repos/.../git/trees/sha?recursive=1
    GH-->>GM: full file tree
    GM-->>LD: filtered list of .excalidraw files

    alt files found
        LD-->>User: show file list
        User->>LD: clicks on a file
    else no files found
        LD-->>User: show create-new-file form
        User->>LD: enters new file path and clicks Create
        LD->>GM: commitFile(token, config, emptyJson, message)
        GM->>GH: PUT /repos/.../contents/path
        GH-->>GM: success
    end

    LD->>GM: getFileContent(token, owner, repo, branch, path)
    GM->>GH: GET /repos/.../contents/path?ref=branch
    GH-->>GM: base64-encoded file content
    GM-->>LD: decoded JSON string
    LD->>GM: setConfig(config)
    LD->>App: onLoad with json and config
    App->>App: loadFromBlob and restoreElements
    App->>App: updateScene and scrollToContent
    LD->>LD: setIsOpen(false)
```

### 4.4 Class / Component Diagram

```mermaid
classDiagram
    class GitHubManager {
        <<module>>
        +getToken() string
        +setToken(token)
        +clearToken()
        +getConfig() GitHubConfig
        +setConfig(config)
        +validateToken(token) string
        +listRepos(token) GitHubRepo[]
        +listBranches(token, owner, repo) GitHubBranch[]
        +listExcalidrawFiles(token, owner, repo, branch) GitHubFile[]
        +getFileContent(token, owner, repo, branch, path) string
        +commitFile(token, config, content, message)
    }

    class GitHubConfig {
        +owner: string
        +repo: string
        +branch: string
        +path: string
    }

    class GitHubSaveDialog {
        +excalidrawAPI: ExcalidrawAPI
        -step: token | repo | commit | success
        -handleConnect()
        -handleCommit()
        -handleDisconnect()
        +render() JSX
    }

    class GitHubLoadDialog {
        +onLoad: LoadedSceneCallback
        -step: token | repo | files | loading
        -handleConnect()
        -handleSelectFile()
        -handleCreateFile()
        +render() JSX
    }

    class ExcalidrawWrapper {
        -activeGitHubConfig: GitHubConfig
        -handleGitHubLoad(scene)
        -keydown listener Ctrl+S
        +render() JSX
    }

    class AppMainMenu {
        +render() JSX
    }

    class AppWelcomeScreen {
        +render() JSX
    }

    class Atoms {
        <<jotai>>
        +gitHubSaveDialogOpenAtom: boolean
        +gitHubSaveQuickModeAtom: boolean
        +activeGitHubConfigAtom: GitHubConfig
        +gitHubLoadDialogOpenAtom: boolean
    }

    GitHubSaveDialog --> GitHubManager : calls
    GitHubLoadDialog --> GitHubManager : calls
    GitHubSaveDialog --> GitHubConfig : reads/writes
    GitHubLoadDialog --> GitHubConfig : writes
    GitHubManager --> GitHubConfig : persists in localStorage
    ExcalidrawWrapper --> GitHubSaveDialog : mounts
    ExcalidrawWrapper --> GitHubLoadDialog : mounts, handles onLoad
    AppMainMenu --> Atoms : writes gitHubLoadDialogOpenAtom
    AppWelcomeScreen --> Atoms : writes gitHubLoadDialogOpenAtom
    ExcalidrawWrapper --> Atoms : reads activeGitHubConfigAtom
    GitHubSaveDialog --> Atoms : reads/writes save atoms
    GitHubLoadDialog --> Atoms : reads/writes load atom
```

---

## 5. Fix Source Code

### 5.1 `excalidraw-app/data/GitHubManager.ts` — New GitHub API Service

```diff
+const STORAGE_KEY_TOKEN = "excalidraw-github-token";
+const STORAGE_KEY_CONFIG = "excalidraw-github-config";
+const API_BASE = "https://api.github.com";
+
+export const GitHubManager = {
+  getToken(): string | null {
+    return localStorage.getItem(STORAGE_KEY_TOKEN);
+  },
+  setToken(token: string) {
+    localStorage.setItem(STORAGE_KEY_TOKEN, token);
+  },
+  clearToken() {
+    localStorage.removeItem(STORAGE_KEY_TOKEN);
+    localStorage.removeItem(STORAGE_KEY_CONFIG);
+  },
+  async commitFile(token, config, content, message) {
+    const endpoint = `/repos/${owner}/${repo}/contents/${path}`;
+    let sha: string | undefined;
+    try {
+      const existing = await ghFetch<{ sha: string }>(token, `${endpoint}?ref=${branch}`);
+      sha = existing.sha;
+    } catch { /* file does not exist yet */ }
+    const body = {
+      message,
+      content: btoa(unescape(encodeURIComponent(content))),
+      branch,
+      ...(sha ? { sha } : {}),
+    };
+    await ghFetch(token, endpoint, { method: "PUT", body: JSON.stringify(body) });
+  },
+  // ...listRepos, listBranches, listExcalidrawFiles, getFileContent
+};
```

`GitHubManager` is a pure service module with no React dependencies — it contains all GitHub API logic in one place. It persists the PAT and the last-used repo config in `localStorage` so the user does not need to re-authenticate on page reload. The `commitFile` method first checks whether the file exists (to retrieve its SHA), because the GitHub Contents API requires the current SHA when updating an existing file; if the file is new, the SHA is omitted. Content is UTF-8 encoded and converted to base64 before being sent, as required by the API.

### 5.2 `excalidraw-app/components/GitHubSaveDialog.tsx` — Save Dialog and Shared Atoms

```diff
+export const gitHubSaveDialogOpenAtom = atom(false);
+export const gitHubSaveQuickModeAtom = atom(false);
+export const activeGitHubConfigAtom = atom<GitHubConfig | null>(
+  GitHubManager.getConfig(),
+);
+
+export const GitHubSaveDialog: React.FC<Props> = ({ excalidrawAPI }) => {
+  const [step, setStep] = useState<Step>(() =>
+    GitHubManager.getToken() ? "repo" : "token",
+  );
+  // ...
+  useEffect(() => {
+    if (isOpen && isQuickMode) {
+      const cfg = GitHubManager.getConfig();
+      if (GitHubManager.getToken() && cfg) {
+        setStep("commit"); // skip straight to commit
+        return;
+      }
+      setIsQuickMode(false);
+    }
+  }, [isOpen, isQuickMode]);
+  // ...
+};
```

The dialog follows a four-step wizard pattern (`token → repo → commit → success`). Each step is rendered conditionally based on the `step` state variable. The Jotai atoms (`gitHubSaveDialogOpenAtom`, `gitHubSaveQuickModeAtom`, `activeGitHubConfigAtom`) are defined here and exported so that any component in the app can open the dialog or read the active config without prop drilling. The `activeGitHubConfigAtom` is initialized from `localStorage` at module load time, so the quick-save shortcut is available immediately on page load if the user previously saved to GitHub.

### 5.3 `excalidraw-app/components/GitHubLoadDialog.tsx` — Load Dialog

```diff
+export const gitHubLoadDialogOpenAtom = atom(false);
+
+export const GitHubLoadDialog: React.FC<Props> = ({ onLoad }) => {
+  const [step, setStep] = useState<Step>(() =>
+    GitHubManager.getToken() ? "repo" : "token",
+  );
+  // ...
+  const handleSelectFile = async (filePath: string) => {
+    setStep("loading");
+    const json = await GitHubManager.getFileContent(token, owner, repo, branch, filePath);
+    const config = { owner, repo, branch, path: filePath };
+    GitHubManager.setConfig(config);
+    setActiveConfig(config);  // enables Ctrl+S immediately after load
+    onLoad({ json, config });
+    setIsOpen(false);
+  };
+  // ...
+};
```

The load dialog mirrors the save dialog's authentication and repo-selection flow. After a file is selected and loaded, it calls `GitHubManager.setConfig()` and updates `activeGitHubConfigAtom` — this is what enables the `Ctrl+S` quick-save shortcut immediately after loading, without requiring the user to go through the save dialog first. The `onLoad` callback is handled in `App.tsx`, which deserializes the JSON and restores the scene.

### 5.4 `excalidraw-app/App.tsx` — Integration, Keyboard Shortcut, Load Handler

```diff
+  const handleGitHubLoad = useCallback(
+    async ({ json }: LoadedScene) => {
+      const blob = new Blob([json], { type: "application/vnd.excalidraw+json" });
+      const data = await loadFromBlob(blob, excalidrawAPI.getAppState(), excalidrawAPI.getSceneElements());
+      excalidrawAPI.updateScene({
+        elements: restoreElements(data.elements, null, { repairBindings: true }),
+        appState: restoreAppState(data.appState, null),
+        captureUpdate: CaptureUpdateAction.IMMEDIATELY,
+      });
+      excalidrawAPI.scrollToContent(undefined, { fitToContent: true });
+    },
+    [excalidrawAPI],
+  );
+
+  useEffect(() => {
+    const handleKeyDown = (e: KeyboardEvent) => {
+      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "s") {
+        if (activeGitHubConfig) {
+          e.preventDefault();
+          e.stopPropagation();
+          setGitHubSaveQuickMode(true);
+          setGitHubSaveDialogOpen(true);
+        }
+      }
+    };
+    window.addEventListener("keydown", handleKeyDown, true);
+    return () => window.removeEventListener("keydown", handleKeyDown, true);
+  }, [activeGitHubConfig, setGitHubSaveQuickMode, setGitHubSaveDialogOpen]);
```

`handleGitHubLoad` is the bridge between the load dialog and the Excalidraw canvas. It receives the raw JSON string, wraps it in a `Blob` with the correct MIME type, uses Excalidraw's own `loadFromBlob` utility to parse and validate it, then calls `updateScene` to replace the canvas contents. The `scrollToContent` call ensures the user sees the loaded drawing immediately.

The `Ctrl+S` listener is registered in the **capture phase** (`true` as the third argument to `addEventListener`). This is critical: Excalidraw registers its own `keydown` handler in the bubble phase, which would normally intercept `Ctrl+S` to trigger its built-in save action. By using the capture phase, the GitHub handler runs first and calls `stopPropagation()` to prevent Excalidraw's handler from firing — but only when `activeGitHubConfig` is set, leaving the default behavior unchanged for users who have not connected to GitHub.

### 5.5 `excalidraw-app/components/AppMainMenu.tsx` and `AppWelcomeScreen.tsx` — Entry Points

```diff
+  <MainMenu.Item
+    icon={<GitHubIcon />}
+    onSelect={() => openGitHubLoadDialog(true)}
+  >
+    Load from GitHub
+  </MainMenu.Item>
```

```diff
+  <WelcomeScreen.Center.MenuItem
+    onSelect={() => openGitHubLoadDialog(true)}
+    icon={<div style={{ width: "1.2rem", height: "1.2rem" }}><GitHubIcon /></div>}
+  >
+    Load from GitHub
+  </WelcomeScreen.Center.MenuItem>
```

Both entry points do the same thing: write `true` to `gitHubLoadDialogOpenAtom` via `useSetAtom`. This triggers the `GitHubLoadDialog` (which is always mounted in `App.tsx`) to open. By using a Jotai atom instead of a prop callback, neither the main menu nor the welcome screen needs a direct reference to the dialog component — they are fully decoupled.

### 5.6 `packages/excalidraw/locales/en.json` — i18n Strings

```diff
+  "github": {
+    "save": {
+      "dialogTitle": "Save to GitHub",
+      "dialogTitleQuick": "Quick Save to GitHub",
+      "token": { "description": "...", "connectBtn": "Connect", ... },
+      "repo":   { "repoLabel": "Repository", "nextBtn": "Next", ... },
+      "commit": { "commitBtn": "Commit", "backBtn": "← Back", ... },
+      "success": { "committed": "✓ Committed to", "doneBtn": "Done" }
+    },
+    "load": { ... },
+    "errors": {
+      "invalidToken": "Invalid token. Please try again.",
+      "commitFailed": "Commit failed. Please try again.",
+      ...
+    }
+  }
```

All user-visible strings in both dialogs are added to the English locale file under a dedicated `github` namespace. This follows the existing project convention of using `t("key")` calls for all UI text, enabling future translation of the feature without code changes.

---

## 6. Submit the Fix

### 6.1 Pull Request Metadata

| Field | Value |
|-------|-------|
| **PR number** | [PLACEHOLDER — adicionar número da PR] |
| **Title** | [Feature] GitHub Integration — Load and Save Excalidraw Files from GitHub Repositories |
| **Branch** | `gpedralho:feat/git-integration` → `excalidraw:master` |
| **Commits** | 2 (`feat: add git intgration`, `feat: add translation`) |
| **Files changed** | 9 |
| **Lines added** | +1681 |
| **Lines removed** | -30 |
| **Status** | Open / Under Review |
| **PR URL** | https://github.com/excalidraw/excalidraw/pull/11160 |
