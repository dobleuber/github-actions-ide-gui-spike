# GitHub Actions IDE GUI Spike

This repository validates whether GitHub-hosted Ubuntu runners can support basic GUI automation for desktop IDEs.

The spike intentionally does **not** test any product extension. It only verifies that a runner can:

- start a virtual desktop with Xvfb;
- launch VS Code, Cursor, Windsurf, and Antigravity;
- simulate keyboard input;
- capture screenshots;
- record a short video;
- upload evidence as workflow artifacts.

## How to run

1. Open the **Actions** tab.
2. Select **IDE GUI Spike**.
3. Click **Run workflow**.
4. Download the artifacts from the completed run:
   - `vscode-gui-spike-evidence`
   - `cursor-gui-spike-evidence`
   - `windsurf-gui-spike-evidence`
   - `antigravity-gui-spike-evidence`

## Pass criteria

The spike is considered successful for an IDE when its artifact contains:

- `*-opened.png` showing the IDE window;
- `*-command-palette.png` showing the command palette after synthetic keyboard input;
- `*-gui-spike.mp4` showing the IDE session;
- logs such as `xvfb.log`, `openbox.log`, `ffmpeg.log`, and IDE logs.

## Scope

This validates the CI GUI substrate only:

```text
GitHub Actions Ubuntu runner
  -> Xvfb virtual display
  -> Openbox window manager
  -> VS Code / Cursor / Windsurf / Antigravity
  -> xdotool keyboard input
  -> screenshots + video artifacts
```

It does not validate:

- IDE account authentication;
- extension installation;
- N|Solid workflows;
- Agent-S;
- Midscene.js;
- long-run stability.

Those can be layered on only after this basic desktop substrate works.

## Notes

- VS Code is installed from Microsoft's Linux package repository.
- Cursor is downloaded from Cursor's stable Linux download API as an AppImage and extracted before execution.
- Windsurf is downloaded from Windsurf's stable Linux redirect endpoint as a tarball and extracted before execution.
- Antigravity is downloaded from the Linux tarball linked by Antigravity's download page and extracted before execution.
- The workflow uses `workflow_dispatch` only, so it does not run automatically on push or pull request.
