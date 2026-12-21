# Using Pawse

How a Pawse break runs from arrival to leaving, how to skip one, what the tray and Control Panel offer, and what each setting does.

## How a break works

1. **Arrival.** When the timer is due, a full-size transparent window opens on the primary display, always on top. On macOS it sits above the menu bar and Dock and over full-screen apps. The Control Panel is hidden while the break runs. The dog fades in and, after about two seconds, the countdown starts.
2. **Countdown.** A thought bubble types out the current message, a ring counts down, and a chime plays if sound is on. Messages rotate in order, one per break. The keyboard is swallowed and the mouse cursor is hidden.
3. **The question.** When the countdown reaches zero the dog woofs and asks "One more thing, are you happy?" with two buttons: **Yes!** and **Not really**. You can also press `Y` or `N`.
4. **Reaction.** Yes plays a happy animation with floating hearts and a closing chime (the hearts are drawn by the 3D dog). Not really plays a sad animation and a paw-hug message. After about 2.8 seconds the dog leaves.
5. **After.** The window closes, the Control Panel returns if it was open, your answer is logged, and the next break is scheduled from that moment.

## Skipping a break

Hold `ESC` for 3 seconds (configurable from 1 to 10). A "keep holding esc to skip" pill with a progress bar appears while you hold. A skipped break is logged as `skipped`.

Turn off **Emergency escape** in the Control Panel for hard mode. Pawse does not fight the operating system: force-quit and the task manager still work.

## The Control Panel

The header shows the next break time, or "Paused until ..." when paused, or "Break in progress". It has a **Pause 1h** button that becomes **Resume**.

### Schedule

- **Break every**: minutes between breaks, 1 to 720.
- **Fixed times**: add times of day with the time picker. When any are set, they replace the interval and the next break is the soonest listed time after now, today or tomorrow. Click a time chip to remove it.

### The break

- **Break length**: seconds of countdown, 5 to 600.
- **Messages**: one per line; blank lines are dropped. If you clear them all the three defaults return.
- **Sound**: a synthesized chime and woof made with WebAudio. No audio files are used.
- **Emergency escape** and **ESC hold time**.

### Your dog

- **Name**: up to 24 characters, used in the question and reactions.
- **Style**: Auto uses the real-dog video when a complete clip set exists, otherwise the 3D dog. Real (video) and 3D (procedural) force one or the other.
- **Coat**: golden, cream, red, chocolate, or any custom colour. Coat applies to the 3D dog only.

### System

- **Launch at login**: starts Pawse with your computer.

### Mood after breaks

A strip shows your last 30 answers and a summary such as "3/4 happy breaks recently". It is read from a local file; see [Privacy](privacy.md).

## Try and pause

**Try a break now** in the Control Panel and **Take a break now** in the tray both start a break immediately. **Pause for 1 hour** in the tray or **Pause 1h** in the panel stops breaks for 60 minutes. A pause is held in memory and does not survive quitting Pawse.

## Behaviour notes

- Only one break runs at a time.
- Changes take effect when you press **Save**.
- The dog options are described further in [Custom dog](custom-dog.md); stored values are in [Configuration](configuration.md).
