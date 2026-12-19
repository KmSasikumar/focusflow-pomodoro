# FocusFlow

FocusFlow pairs a 25-minute Pomodoro timer with a personal task list.

## Run locally

Open `index.html` in a modern browser. No installation, server, build step or internet connection is needed.

## Using FocusFlow

- Select **Start** to begin. The countdown and shrinking ring show time remaining. Pause and resume as needed, or reset to 25 minutes.
- At 00:00 the timer displays **Session complete**. Select Start for another session.
- Type a task and press Enter or select **Add**. Blank entries are rejected.
- Check or uncheck tasks to update the completed count. Use the trash button to delete a task. An empty list shows a prompt.
- Use Tab to move between controls and Space to toggle a checkbox. The two panels stack on small screens.

## Technology and storage

The single HTML file contains vanilla JavaScript, CSS and inline SVG icons. There are no external dependencies.

Tasks and completion states are saved in browser localStorage. Reopen the same file in the same browser profile to keep your list. Local file storage behavior varies by browser. If storage is blocked, changes may be lost on reload. Reloading resets the timer.
