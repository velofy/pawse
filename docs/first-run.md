# First run

What happens the first time you open Pawse: the Control Panel, the tray or menu bar icon, the default schedule, and the operating system prompts to expect.

## What you see

On launch Pawse creates its settings file with defaults and opens the **Pawse Control Panel** window. The app also adds an icon to the macOS menu bar or the Windows system tray. On macOS Pawse runs as an accessory app, so it does not appear in the Dock.

Closing the Control Panel does not quit Pawse. It keeps running from the tray. Only **Quit Pawse** in the tray menu exits it. Starting Pawse a second time does not open a second copy; it opens the Control Panel of the running one.

## The tray menu

Click the tray icon to open the menu:

- Take a break now
- Pause for 1 hour
- Resume breaks
- Open Control Panel
- Quit Pawse

## Defaults

- Break every 45 minutes, counted from launch.
- Break length 30 seconds.
- Dog named Biscuit, golden coat, style Auto.
- Sound on, ESC escape on with a 3 second hold, launch at login off.
- Three built-in messages that rotate.

The Control Panel header shows the time of the next break. Change anything and press **Save**; the schedule restarts from the moment you save.

## Operating system prompts

The app code does not request camera, microphone, screen recording, or accessibility permission. What you may see comes from the system:

- **macOS Gatekeeper** or **Windows SmartScreen** on first launch of the unsigned build. See [Troubleshooting](troubleshooting.md).
- If you enable **Launch at login**, macOS registers a launch agent for Pawse.

Try it now with **Try a break now** in the Control Panel. The next page, [Using Pawse](using-pawse.md), explains what happens.
