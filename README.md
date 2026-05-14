# GitHub Actions IDE GUI Spike

This repository validates whether GitHub-hosted Ubuntu runners can support basic GUI automation for desktop IDEs.

The spike intentionally does **not** test any product extension. It only verifies that a runner can:

- start a virtual desktop with Xvfb;
- launch VS Code and Cursor;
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
  -> VS Code / Cursor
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
- Cursor is downloaded as a Linux AppImage from Cursor's download endpoint and extracted before execution. If Cursor changes its download endpoint or AppImage behavior, the Cursor matrix leg may need adjustment.
- The workflow uses `workflow_dispatch` only, so it does not run automatically on push or pull request.
